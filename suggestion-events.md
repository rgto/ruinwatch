# Sugestões de Eventos & Conteúdo para o Servidor

Brainstorm de features que vão **além** das alavancas estáticas em
`src/DiIiS-NA/D3-GameServer/GameModsConfig.cs` (arquivo gerado: `config.mods.json`).
A ideia é dar ao admin ferramentas de **eventos temporários** e ao player
**objetivos novos** que renovem o gameplay sem precisar adicionar conteúdo
artístico (mantendo a regra de originalidade D3 — só ativar/expor o que já
existe nos dados CASC, ou compor sistemas a partir do que o servidor já tem).

Organizado por **esforço × impacto**. Os blocos `[Já tem]` apontam o que
existe no código que pode ser reaproveitado em vez de reescrever.

---

## TIER 0 — "Liga e usa" (1 a 3 dias de código cada)

São features que **multiplicam o que já existe** via novos campos em
`config.mods.json` + um agendador simples. Custo baixo, retorno alto.

### 1. Sistema de Eventos Agendados (fundação dos demais)

Crie uma classe `ScheduledEventsConfig` em `GameModsConfig.cs` que defina
"janelas de evento" (start/end UTC + flags). O `Game.Tick()` lê o `DateTime.UtcNow`
e ativa multipliers temporários por cima dos valores base.

```jsonc
"ScheduledEvents": {
  "Enabled": true,
  "Active": [
    {
      "Name": "DoubleXPWeekend",
      "StartUtc": "2026-05-10T00:00:00Z",
      "EndUtc":   "2026-05-12T23:59:59Z",
      "ExperienceMultiplier": 2.0,
      "DropMultiplier": 1.0,
      "GoldMultiplier": 1.0,
      "BroadcastChat": true
    }
  ]
}
```

Integração: na leitura de `RateConfig.Experience` em [Player.cs](src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Player.cs)
(busque pela linha que aplica o XP modifier), multiplicar pelo `ActiveEvent.ExperienceMultiplier`
quando a janela for atual.

**Por que ligar isso primeiro:** todos os outros eventos abaixo (Goblin Hour,
Bloodbath, Kanai 5x) viram **um item no array** em vez de feature individual.

---

### 2. Goblin Hour / Goblin Rush

Aumenta a chance de spawn de [Goblin.cs](src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Goblin.cs)
em ~10x durante a janela. O Goblin já tem `3x HP` e brain de fuga prontos,
só precisa **forçar mais spawns**.

Onde mexer:
- [WorldGenerator.cs](src/DiIiS-NA/D3-GameServer/GSSystem/GeneratorsSystem/WorldGenerator.cs) — onde a tabela de spawn rola, adicionar um boost na chance dos `_treasuregoblin_*`
- Variantes raras: rolar entre as ~12 sub-espécies que existem nos SNOs (Malevolent Tormentor, Gem Hoarder, Blood Thief, Insufferable Miscreant, etc.) — cada uma dropa loot temático.

**Variante "King Goblin"**: 1 em cada N spawns vira um goblin gigante com HP
`Hitpoints_Max *= 50f` e dropa **gem socketada + crafting mat garantido**.
Anuncia no chat global quando aparece (ver §11 Discord/Chat).

---

### 3. Bloody Tuesday — "Todo mob é elite"

Toggle que força `MonsterAffixGenerator` a tratar **100% dos monstros normais
como Champion** durante a janela. O sistema já existe em
[MonsterAffixGenerator.cs](src/DiIiS-NA/D3-GameServer/GSSystem/GeneratorsSystem/MonsterAffixGenerator.cs)
— só não tem o gate para forçar.

Risco: vira um inferno em difficulty alta. Mitigação:
- Aplica só se `difficulty <= Master`
- Ou: reduz `Boss.HealthMultiplier` em 30% durante o evento
- Cap de affixes no monstro (ex: máx 1 affix em vez de 2-3)

---

### 4. Pinata Festival — Chests "Vomitam" Loot

Já tem `ChestEquipDrops.ItemCountMultiplier` em
[GameModsConfig.cs:288](src/DiIiS-NA/D3-GameServer/GameModsConfig.cs:288).
Durante o evento, server seta esse multiplier de `1.0 → 5.0` e
`LegendaryPct` salta de 20% → 60% nos baús normais.

Combina muito bem com Goblin Hour (ambos viram "loot rain").

---

### 5. Conduit Pylon Hour (NÃO EXISTE no código — vale criar)

`Glob` por `*Pylon*.cs` retornou vazio — o servidor **não tem o sistema de
Pylons** que aparece em Greater Rifts vanilla. Implementar uma das alavancas
mais queridas do D3:

- **Power Pylon**: dano +400% por 30s
- **Channeling Pylon**: skills sem cooldown / mana grátis
- **Shield Pylon**: invulnerável
- **Speed Pylon**: movement +100%
- **Conduit Pylon**: lightning AOE auto-cast (o "favorito")

Como construir: copiar [Shrine.cs](src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Shrine.cs)
(60 linhas), trocar SNOs (`_x1_neph_pylon_*` existe nos dados), e criar 5
buffs novos análogos ao `ShrineBlessedBuff`.

Pode ser ativado **só** durante GR (já gated em `GameMode.Portals`) ou
spawnar em qualquer mapa durante "Conduit Hour".

---

## TIER 1 — Médio prazo (1 a 2 semanas)

### 6. Sistema de Daily/Weekly Bounties Especiais

O servidor já tem **toda a infraestrutura de bounty** carregada nos
`stringlist/Quest_x1_AdventureMode_BountyTurnin_*` e nas implementações em
[QuestSystem/Events.cs](src/DiIiS-NA/D3-GameServer/GSSystem/QuestSystem/Events.cs).

Faltando: um wrapper que **rola N bounties aleatórias por dia/semana** com
recompensa especial. Estrutura sugerida:

| Tipo | Reset | Quantidade | Recompensa |
|---|---|---|---|
| Daily | 24h | 3 bounties | 1 Death's Breath + 50% bonus XP |
| Weekly | 7d | 5 bounties | 1 Forgotten Soul + crafting mat |
| Account-wide | Mensal | 20 cumulativas | 1 Primal Ancient garantido |

Persistência: tabela nova `DBDailyProgress` no Entity Framework (já tem
`DBAchievements` em [Entities/](src/DiIiS-NA/Core/Storage/AccountDataBase/Entities/)
como referência de schema).

---

### 7. Echoing Nightmare-style — Onda Infinita

Um portal especial em New Tristram (use um actor existente tipo
`_x1_pand_ext_demonpot_a`) que abre uma instância de **arena com waves**
que escalam infinitamente. Score = waves sobrevividas. Recompensa por marco
(wave 10, 25, 50…).

Reaproveita `WavedInvasion` que já existe em
[QuestEvents/WavedInvasion.cs](src/DiIiS-NA/D3-GameServer/GSSystem/QuestSystem/QuestEvents/WavedInvasion.cs)
— só precisa de uma config nova de "wave indefinida com escalonamento por tier".

---

### 8. Loot Filter Customizável por Player

Já existe `Items.EnableLootFiltering` + `LootBlacklist` global em
`GameModsConfig`. Expandir para **per-account** (salvo em DB):

- Player escolhe rarities mínimas que aparecem no chão
- Filtro por tipo (não mostrar 2H Crossbow se eu sou Wizard)
- Auto-pickup de gems/crafting mats

Quality-of-life enorme — players de QV alta vão notar imediatamente.

---

### 9. Conquests / Achievements de Servidor

Já tem [AchievementManager.cs](src/DiIiS-NA/D3-GameServer/AchievementSystem/AchievementManager.cs)
funcionando. Adicionar uma camada de **conquests temáticas** (não persistem
no client D3, ficam só no servidor):

- *"Speedrun"*: terminar Acto I em < 30 min
- *"Sem dano"*: matar boss sem tomar HP
- *"Hardcore Hero"*: 100% de bounties em HC sem morrer
- *"Goblin Slayer"*: matar 100 goblins em uma temporada

Recompensa: **título cosmético** que aparece no chat (ex: `[Speedrunner] Pablo: olá`).
Custo de implementação: hooks no `ChatMessage` + flag no DB. Sem arte nova.

---

## TIER 2 — Long haul (3+ semanas, mas dão MUITA retenção)

### 10. Season System (Temporadas)

O `Bnet_SeasonJourney.stl` existe nos stringlists, mas
`Glob "*Season*.cs"` só achou um proto. **O sistema não está implementado.**

MVP de Season:
- Flag por GameAccount: `SeasonId` (int)
- Personagens com `SeasonId == CurrentSeasonId` veem stash separada e ladder própria
- Toda 8-12 semanas, admin roda comando que:
  - Move chars de Season para Non-Season
  - Reseta paragon
  - Premia top X do ladder
- Ladder ranqueia por **maior GR completada solo** (já tem o GR completion event)

Sem isso o servidor fica "estático" depois que os early adopters atingem
end-game. Com isso, todo trimestre tem reset de hype.

---

### 11. Anúncios Globais (Discord + Chat in-game)

Já tem [EventsModule.cs](src/DiIiS-NA/Core/Discord/Modules/EventsModule.cs)
com `EventsChannelId` configurado. Hoje só tem `!announce_event` manual.

Adicionar **hooks automáticos** que postam no Discord (e opcionalmente no
chat global do jogo):

- **Primal Ancient** dropou — "Pablo achou um Primal Ancient: Mara's Kaleidoscope!"
- **Boss morto pela primeira vez** na semana — "Diablo caiu para o player X em T16!"
- **GR record** quebrado — leaderboard
- **Treasure Goblin King** spawn — "King Goblin avistado em [zona]"
- **Player atingiu Paragon 1000** — milestone

Hooks já estão fáceis: o `LootManager` sabe quando dropa Primal (campo
`Ancient_Rank == 2` em [AncientPrimalRoller.cs](src/DiIiS-NA/D3-GameServer/GSSystem/DataDriven/Loot/AncientPrimalRoller.cs)),
e o servidor já tem o `Bot.cs` Discord conectado.

---

### 12. Battle Pass Cosmético (sem precisar de arte nova)

Players ganham XP de "batalha" por jogar (rifts, bounties, kills). XP destrava:
- **Pets** que já existem nos dados CASC (você só não está habilitando o drop)
- **Wings** vanilla (Imperius, Diablo, etc. — todos têm SNO)
- **Pennants/Banners**
- **Frames de portrait**
- **Títulos de chat** ([Champion of Sanctuary], etc.)

Tudo isso já está nos dumps do CASC — é questão de mapear os SNOs e
dar como reward no DB. **Nada de criar asset novo.** Mesmo escopo do
preserve-originality fix philosophy.

---

### 13. Whimsydale / Goblin Realm

Os mapas existem nos dados (`a1trDun_Cave_Rainbow_*`, `Whimsyshire_Boss`).
Hoje provavelmente os SNOs estão lá mas o **trigger de entrada** não.

Implementação: 1 em cada N kills de goblin, em vez de fugir, ele abre um
portal verde para Whimsydale. Joga ouro absurdo + chance ↑↑ de Cosmic Wings.

Usa o mesmo padrão de portal de Rift que já existe em
[RiftPortalWiring.cs](src/DiIiS-NA/D3-GameServer/GSSystem/GeneratorsSystem/RiftPortalWiring.cs).

---

## TIER 3 — Ideias menores / "polish" que somam

### 14. Buffs de Login / Streak Diário
Login dia 1 = +5% XP por 1h. Dia 7 consecutivo = +50% XP + 1 Death's Breath.
Persistência simples no DBAccount (já tem `LastLogin`).

### 15. Marketplace / Trade Window persistente
Player lista item por X gold/blood shards no AH offline. Roda um cron que
expira ofertas antigas. Cuidado com econoexploit — testar antes em difficulty
fechada.

### 16. Hardcore Bonus Rewards
Personagens HC ganham `Rate.Drop *= 1.25` permanente, achievements
exclusivos, e nome aparece em vermelho no chat. Já tem flag de HC no
[Toon.cs](src/DiIiS-NA/BGS-Server/Toons/Toon.cs).

### 17. Random Affix Reroll Day
Domingo: receita do Mystic de "reroll affix" custa 50% menos. Liga via
schedule (§1).

### 18. Difficulty Rush Hour
Toda terça 20h-22h: Torment XV/XVI dão **2x XP** automaticamente (já que
RateConfig tem `ExperienceByDifficulty` per-tier… na verdade não tem,
só `Experience` global. Adicionar dict por difficulty seria 30 linhas).

### 19. Greater Rift "Race"
Top 10 GR completados na semana ganham mat exclusivo. Já tem
[GreaterRiftConfig](src/DiIiS-NA/D3-GameServer/GameModsConfig.cs:166)
e Leaderboard proto em [Leaderboard.cs](src/DiIiSNet/D3/Leaderboard/Leaderboard.cs).
Falta o storage e a UI in-game (pode ser só Discord).

### 20. Custom Vendor "Shadow Merchant"
NPC que aparece em New Tristram **uma vez por dia, 10 minutos**, vende
items aleatórios mas que podem ser legendaries específicos. Reusa
[Kadala.cs](src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Kadala.cs)
como template.

---

## Priorização sugerida

Se você só vai fazer 3 coisas:

1. **§1 ScheduledEvents** (fundação) + **§2 Goblin Hour** + **§4 Pinata Festival** —
   1 semana, transforma config.mods.json num "live service".
2. **§5 Pylons** (~3-5 dias, vira infraestrutura para qualquer evento futuro de
   buff).
3. **§11 Anúncios automáticos no Discord** — gera *FOMO* (jogador vê primal
   dropando no Discord, abre o jogo). 2-3 dias de código.

Esses três cobrem ~70% do "sentir que o servidor está vivo" sem precisar
de arte nova nem implementar Season inteira.

---

## O que evitar (anti-padrões)

- **Drop rate global > 5x** sem janela: economia de Death's Breath / Forgotten
  Soul colapsa, players param de querer farmar — quem comenta isso é o próprio
  comentário em [KadalaConfig.cs:380](src/DiIiS-NA/D3-GameServer/GameModsConfig.cs:380).
- **Eventos sem fim claro**: "double XP for ever" vira o novo baseline e perde
  a graça. Sempre janela com `EndUtc`.
- **Spawnar boss único do quest fora de quest**: quebra triggers do
  [QuestSystem](src/DiIiS-NA/D3-GameServer/GSSystem/QuestSystem/) — testar em
  isolation mode antes de produção.
- **Cosmetics que não existem no CASC**: cai no anti-padrão de "inventar dado
  que o cliente não conhece" — risca-se DC ao broadcast (precedente do bug
  Field0=14 no Altar).
