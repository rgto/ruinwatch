# Quality of Life — Sugestões para o Servidor

Lista de melhorias que **não mudam balanceamento**, só reduzem fricção e
fazem o player sentir que o cliente "respeita o tempo dele". QoL é o tipo
de feature que ninguém comemora quando está, mas todo mundo reclama
quando falta — e segurar player a longo prazo depende mais disso do que
de loot raro.

Organizado por **área do jogo**. Cada item lista:
- 📍 onde mexer no código
- ⚙️ esforço estimado (S/M/L)
- 💎 quão notável é (★/★★/★★★)

Convenção:
- **[Vanilla]** = feature que existe na Blizzard moderna, falta no servidor
- **[Custom]** = QoL que o servidor pode oferecer **além** do vanilla
- **[Já tem]** = parcialmente implementado, só falta polir/expor

---

## 1. Inventário & Stash

Stash é literalmente o problema #1 de retenção em D3 vanilla. Players
abandonam quando enche e não têm onde guardar.

### 1.1 Stash maior por default ★★★ S [Custom]
📍 [Stash.cs](src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Stash.cs) +
[RequestBuySharedStashSlotsMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Inventory/RequestBuySharedStashSlotsMessage.cs)

Subir o número de tabs default de 1 → 5 ou 10. O sistema de **comprar tabs
extras com gold já existe** (mensagem `RequestBuySharedStashSlots`); só
mudar o cap inicial. Player sente diferença no primeiro login.

### 1.2 Aba dedicada para Gems / Mats / Recipes ★★★ M [Custom]
Categoriza items: gems não ocupam tab principal, mats viram um "wallet"
(contador no topo). Já tem `MailDigest` e infra de inventory paging.
Reduz necessidade de stash em ~40%.

### 1.3 Inventory Sort Button ★★★ S [Vanilla]
Ordena items: equip por slot, mats agrupados, gems por tipo. Botão único
no canto. Toda implementação vanilla pós-2.6 tem. Logic é só sort do array
em [Inventory.cs](src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Inventory.cs).

### 1.4 Stash Search Bar ★★★ M [Vanilla]
Campo de texto que filtra items por nome/affix. Server-side: filter no
`DBInventory` query. Mata a dor de ter 200 ancients e procurar 1.

### 1.5 Lock de Item ★★ S [Vanilla]
Click direito + opção "lock" → não pode ser dropado, salvado, ou vendido
acidentalmente. Flag bool no `DBInventory` row. Salva BiS rolls de chorar
em fórum.

### 1.6 Mark as Junk ★★ S [Custom]
Inverso do lock: marca legendaries para salvage automático ao próximo
"Salvage All". Já tem [TrySalvageAllMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Artisan/TrySalvageAllMessage.cs)
— só adiciona um filtro "junk-marked".

### 1.7 Inventory Search por affix ★★ M [Custom]
Tipo: digita `socket` → highlight items com socket. Digita `crit` →
highlight com crit chance. Mais sofisticado que 1.4.

### 1.8 Quick-Move ★★ S [Já tem]
[InventoryRequestQuickMoveMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Inventory/InventoryRequestQuickMoveMessage.cs)
existe. Conferir se está bem ligada (Shift+Click manda direto pra stash/
backpack). Se não, é 30 linhas de hook.

---

## 2. Loot & Identify

### 2.1 Auto-Pickup de Gold ★★★ S [Vanilla]
Ouro encosta no player automaticamente em raio de ~30 yards. Vanilla D3
faz isso. `Glob *AutoPickup*` retornou vazio — não tem ainda. Hook em
[Player.cs](src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Player.cs)
no tick: scan actors `Gold` em range, force `OnTargeted`.

### 2.2 Auto-Pickup de Mats e Gems ★★★ S [Custom]
Mesmo que 2.1, mas para Death's Breath / Forgotten Soul / gems / Bounty
Mats. Default ON, toggle via `/autopickup` ou config UI. **Mata 90% das
viagens de town.**

### 2.3 Identify All ★★★ S [Vanilla]
[InventoryIdentifyItemMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Inventory/InventoryIdentifyItemMessage.cs)
identifica 1 a 1. Adicionar comando/botão `IdentifyAll` que itera sobre
unidentified itens da bag. Animação única vez (3-4s) em vez de 1 por item.

### 2.4 Smart Loot Filter por Classe ★★ M [Já tem]
`Items.EnableLootFiltering` + `LootBlacklist` global existe. Faltam:
- Filter per-account (cada player escolhe)
- Auto-blacklist de "wrong class items" (Wizard não vê 2H Crossbow)
- Threshold de quality (esconde whites em T13+)

### 2.5 Show Item Level no tooltip ★ S [Custom]
Tooltip mostra "Item Level: 70" sempre. Útil pra Cube extract checkers
(não-set legs precisam ilvl ≥ 50).

### 2.6 Item Comparison vs Equipped ★★ M [Vanilla]
Hover de item no chão / inventário mostra side-by-side do equipado.
Vanilla D3 tem; vale conferir se já está ligado (provavelmente sim, mas
vale validar).

### 2.7 Drop Animation Skip ★ S [Custom]
Items raros têm fade-in de 1.5s em vanilla — é cinematic mas atrasa.
Toggle "skip flair" para players que farmam.

### 2.8 Pickup Radius Stack ★ S [Vanilla]
Affix "Pickup Radius +N yards" existe nos items mas pouco usado por causa
de gold/orbs. Com auto-pickup (2.1), repurpose: aumenta range de mats e
gems específicos. Já tem `GameAttribute.PickupRadius`.

---

## 3. Vendor, Crafting & Cube

### 3.1 Bulk Salvage por Quality ★★★ S [Custom]
Botões: "Salvage All Whites", "Salvage All Magics", "Salvage All Rares".
Default UI já tem "Salvage All" — só dividir por quality bucket. Reusa
[SalvageResultsMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Artisan/SalvageResultsMessage.cs).

### 3.2 Bulk Gem Upgrade ★★ M [Vanilla]
Hoje (provavelmente): 1 gem upgrade por click. UI: "upgrade até `X` gems"
ou "upgrade até esgotar mats". Reduz tempo de craft de Marquise → Flawless
Royal de ~5 min para 5s.

### 3.3 Recipe Book do Cube ★★ M [Custom]
Tela que lista as 30 receitas do Kanai com **descrição + custo + checagem
de mats**. Hoje player tem que decorar. Já tem mapping em
[AltarNodeEffects.cs](src/DiIiS-NA/D3-GameServer/...) — mesmo padrão pode
servir para Cube recipes.

### 3.4 Auto-fill Cube Slots ★★ S [Custom]
Click direito num receita do book (3.3) → server tenta achar mats no
inventário/stash e preenche. Reusa logic de `ResolveInventoryRequires`
do altar (memo: já implementado e atomic).

### 3.5 Repair Hotkey / Auto-Repair ★ S [Vanilla]
[InventoryRepairAllMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Inventory/InventoryRepairAllMessage.cs)
existe. Adicionar:
- Hotkey global tipo F8
- Toggle "auto-repair when entering town"

### 3.6 Mystic Reroll History ★★ S [Custom]
Mystic vanilla mostra **3-4 últimos rolls** do affix sendo rerollado.
Mostra os últimos **20** ou desde sempre — útil para perceber bias / fraude.

### 3.7 Mystic Bulk Reroll ★★ M [Custom]
"Reroll este affix até dar `crit_chance >= 9.5%` ou esgotar mats."
Server-side loop. Cuidado com econoexploit — cap em 100 rolls por sessão.

### 3.8 Conversion: Mats Inter-Acto ★ S [Vanilla]
Já tem cube recipe vanilla "1 mat de Acto X → 1 de Acto Y". Confere se
funciona; se não, é trivial.

---

## 4. Combat & Death

### 4.1 Death Recap ★★★ M [Custom]
"Você morreu para `Skeleton King` (Arcane Sentry, 12,540 dano físico).
HP: 0 / 450,000."

Hook em [DeathPayload.cs](src/DiIiS-NA/D3-GameServer/GSSystem/PowerSystem/Payloads/DeathPayload.cs)
que captura último damage source. UI: popup com timeline dos últimos 5s.
Em HC, vira quase essencial.

### 4.2 Damage Meter (sessão) ★★ L [Custom]
Para grupo: quem tá causando mais dano? Quem tankou mais? Server tracks,
exibe ao sair do rift. Útil para party feedback.

### 4.3 HP Numeric Toggle ★ S [Vanilla]
"450k / 450k" em texto encima da barra, opcional. Vanilla já tem mas é
default OFF.

### 4.4 Floating Damage Numbers Customization ★ S [Vanilla]
Toggle: cores por tipo de dano, números abreviados (`12.4M` em vez de
`12,453,221`), throttle ("agrupar hits da mesma skill em 0.5s").

### 4.5 Resurrection Spot Picker ★★ M [Custom]
Ao morrer: mostra mapa, click onde quer ressuscitar (entre checkpoints
visitados). Hoje você só tem checkpoint mais próximo.

### 4.6 Skill Cooldown Numeric ★ S [Vanilla]
Mostra "12.4s" em cima da skill em CD. Algumas builds vivem disso.

### 4.7 Buff Timer Numeric ★ S [Vanilla]
Buffs (e shrines!) mostram tempo restante numérico em cima do icone.
Hoje tem barra; numérico ajuda a planejar.

### 4.8 Channeled Skill Range Indicator ★★ M [Custom]
Disintegrate/Whirlwind: outline do alcance. Útil para builds com pickup
radius / cone skills.

---

## 5. Navegação & Mapa

### 5.1 Pin Custom no Minimapa ★★ M [Custom]
Player aperta tecla → coloca marcador no map. Útil para "lembrar onde
era esse evento" ou marcar baú escondido.

### 5.2 Auto-Highlight de Goblin / Elite ★★★ S [Custom]
Em range de revelação, goblins e elites já piscam no map. Adicionar:
- Som distintivo (já tem para goblin? confere)
- Notificação no chat ("⚡ Treasure Goblin spawned in `<area>`")

### 5.3 Waypoint Quick-Travel ★ S [Vanilla]
Hoje (provavelmente): abre map → pick wp → carrega. Tornar 1-click via
hotkeys ou favorite waypoints (★★ M).

### 5.4 Town Portal Speed Up ★ S [Custom]
TP cast time de 5s → 3s (ou até 1s configurable). Vai sentir muito em
farm de bounties.

### 5.5 Skip Cinematics ★★ S [Vanilla]
ESC pula. Confere se está ligado em **todas** as cutscenes (algumas em
[QuestSystem](src/DiIiS-NA/D3-GameServer/GSSystem/QuestSystem/) podem estar
hardcoded).

### 5.6 Skip Dialogue / Conversation ★★ S [Vanilla]
[ConversationManager.cs](src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/ConversationManager.cs)
gerencia o NPC chatter. Garantir que `space` skipa todas, e que conversa
re-listenable em livro de quest depois.

### 5.7 Auto-Enter Rift on Open ★ S [Custom]
Abriu portal de rift → auto-entra player que abriu (party tem 5s pra
entrar manualmente). Skip clique extra.

### 5.8 Bounty Auto-Track Closest ★★ M [Custom]
Player no Adventure Mode → tracker do minimap aponta automaticamente pra
bounty mais próxima desbloqueada no acto atual.

### 5.9 Set Dungeon Direct Access ★★ M [Vanilla]
Hoje precisa achar tomo + ir até Cathedral 1. Adicionar **NPC em New
Tristram** que dá entrada direta uma vez que o set está unlocked. Reduz
fricção massivamente.

---

## 6. Build, Gear & Paragon

### 6.1 Gear Loadout Slots ★★★ L [Custom]
"Save Loadout 1: Speed Farm" / "Loadout 2: GR Push". Click → server troca
todos os 13 slots de uma vez (incluindo gems socketed e cube items).
Salva em DB nova `DBGearLoadout`. **Feature mais pedida em qualquer ARPG
moderno.**

### 6.2 Skill Loadout Salvos ★★ M [Custom]
Mesma ideia para skill bar + runes + passives. 5-10 saved builds por char.

### 6.3 Paragon Preset ★★ M [Custom]
Salva distribuição dos 4 painéis (Core/Offense/Defense/Utility) e pode
trocar com 1 click. Hoje é manual via slider.

### 6.4 Gear Comparison vs BiS ★★ L [Custom]
Tooltip: "Este Mara's é 4% pior que o seu equipped". Calc engine pode
ser ingênuo (DPS bruto + toughness ratio). Não precisa simular skills.

### 6.5 Auto-Equip Best on Level Up ★ S [Custom]
Level 70 fresh char: server auto-equipa items "óbvios" (legendaries que
estão no stash, do tipo certo, com level requirement met). Reduz dor do
power leveling.

### 6.6 Stat Page Detail Toggle ★ S [Vanilla]
Mostra: dano por elemento, resists separados, % buffs ativos. D3 vanilla
expandido em "Details" — verificar se está completo.

### 6.7 Paragon Auto-Distribute Preset ★★ M [Custom]
Marca "every paragon point in Vitality" → próximos paragons auto-aplicam
sem voltar pro menu.

### 6.8 Gem Preset on Items ★★ M [Custom]
Quando swappar com loadout (6.1), gems socketed seguem o item. Server
precisa rastrear gems separadamente — possível com `Inventory_Position`.

---

## 7. Comunicação

### 7.1 /who Command ★★ S [Vanilla]
Lista players online no servidor + classe + paragon. Já tem
[ToonManager.cs](src/DiIiS-NA/BGS-Server/Toons/ToonManager.cs) com toda
a info.

### 7.2 Whisper Persistence ★★ M [Custom]
Conversa privada salva em DB, accessible em `Friends` panel. Hoje
provavelmente só logs em memória.

### 7.3 Mail Anexa Item ★★ M [Já tem]
[DBMail.cs](src/DiIiS-NA/Core/Storage/AccountDataBase/Entities/DBMail.cs)
+ [MailSendMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Mail/MailSendMessage.cs)
existe. Conferir se anexa **item** (não só gold/texto). Se sim → 90% feito.
Player offline trade-friendly.

### 7.4 Friend Status com Localização ★ S [Vanilla]
"Pablo está em Bastion's Keep, T13, GR45". Útil para join request.

### 7.5 Quick-Invite from Recent ★ S [Vanilla]
"Recent partymates" lista os últimos 10 com botão de invite.

### 7.6 Block / Mute Improvements ★ S [Vanilla]
[MuteCommand.cs](src/DiIiS-NA/D3-GameServer/CommandManager/Commands/MuteCommand.cs)
existe (admin?). Player-side mute por nick com timer (24h) seria útil.

### 7.7 Chat Emote Macros ★ S [Custom]
`/me dança`, `/me morto`, `/cheer` com animação. Achievement-style stuff.

### 7.8 Server Status Ticker ★ S [Custom]
Mensagens rotativas no chat global a cada 30 min: total players online,
event ativo, milestone do dia ("Pablo achou o primeiro Primal hoje!").

---

## 8. Display & Acessibilidade

### 8.1 Colorblind Mode ★ S [Custom]
Toggle que troca paleta de damage numbers / item rarities para
deuteranopia/protanopia-friendly. Mapping é só 4-5 cores trocadas no
client config.

### 8.2 Font Size Toggle ★ S [Custom]
Chat / item tooltip podem virar pequenos em 4K. Slider.

### 8.3 Damage Number Throttling ★ S [Vanilla]
Builds com 100 hits/s (Whirlwind) saturam tela. Toggle "agregar".

### 8.4 Toggle Helm Visibility ★ S [Vanilla]
Esconder helm para ver face do char. Vanilla tem; verifica se está
funcional.

### 8.5 Toggle Wings ★ S [Vanilla]
Ligar/desligar asas equipadas. Provavelmente já funciona.

### 8.6 Toggle Pet Visibility ★ S [Custom]
Pet cosmetic em party = bagunça. Toggle pessoal "ver só meu pet".

### 8.7 UI Scale Slider ★ S [Vanilla]
75% / 100% / 125%. Inventário ocupar tela inteira incomoda.

### 8.8 Dark / Light Tooltip Theme ★ S [Custom]
Cosmético. Player escolhe.

---

## 9. Account-Wide

### 9.1 Stash Compartilhada ★★★ S [Vanilla]
[Stash.cs](src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Stash.cs)
provavelmente já é shared (vanilla é). Confere. Se não, é mover de
`DBToon.Stash` para `DBAccount.Stash`.

### 9.2 Paragon Compartilhado ★★ M [Vanilla]
Vanilla 2.4+ é account-wide split por HC/SC + Season. Confere o schema
no DB. Se for per-char, migrar.

### 9.3 Achievements Compartilhados ★★ S [Vanilla]
[DBAchievements.cs](src/DiIiS-NA/Core/Storage/AccountDataBase/Entities/DBAchievements.cs)
parece account-level. Confere que não está duplicando por char.

### 9.4 Crafting Plans Compartilhados ★ S [Vanilla]
Aprendeu uma receita rara → todos os chars veem.

### 9.5 Cube Powers Compartilhados ★ S [Vanilla]
Extracted no Kanai → toda a conta usa. (Tema do Altar/Cube — confere).

### 9.6 Gold Compartilhado (opt-in) ★★ M [Custom]
Toggle "share gold across chars". Default off (alguns players gostam de
silos). Quando on, todo char gasta do mesmo pool.

### 9.7 Bounty Mat Cache Compartilhado ★ S [Custom]
Mat de bounty (Khanduran Rune etc.) cap de 99 hoje. Subir cap para 999
e ser account-wide é grande QoL.

---

## 10. Server Admin & Player Tools

### 10.1 In-Game Server Status ★ S [Custom]
`/status` mostra uptime, players online, event ativo, latência. Build em
cima do
[InfoCommand.cs](src/DiIiS-NA/D3-GameServer/CommandManager/Commands/InfoCommand.cs)
existente.

### 10.2 Replay / Spectator Mode ★★ L [Custom]
Admin / leader pode "spectate" outro player (só para party? para tudo?
escolhe). Útil para resolver report de hack/cheat sem screenshot.
[PlayerSetCameraObserverMessage.cs](src/DiIiS-NA/D3-GameServer/MessageSystem/Message/Definitions/Player/PlayerSetCameraObserverMessage.cs)
existe — backbone provavelmente está lá.

### 10.3 Time Played Counter ★ S [Vanilla]
"Total played: 142h. This char: 38h." Stat simples. Mostra na tela de
char-select e em status.

### 10.4 Played-with Friends Tracker ★ S [Custom]
"Você jogou 12h com Beroli." Útil para "quem é meu duo principal".

### 10.5 Death Counter ★ S [Vanilla]
SC: contador. HC: avisa "você morreu N vezes em X chars" — pode virar
achievement reverso.

### 10.6 Restart-Quest Friendly ★★ M [Custom]
Ao terminar campaign, opção "replay this quest" sem refazer tudo. Hoje
você precisa criar novo char.

### 10.7 Leaderboard In-Game ★★ L [Custom]
[Leaderboard.cs](src/DiIiSNet/D3/Leaderboard/Leaderboard.cs) é só proto.
UI no client mostrar top 10 GR / paragon / DPS é trabalhão mas vira a
feature mais "olhada" do servidor.

### 10.8 Auto-pause em Solo ★ S [Custom]
Player solo abre menu → mundo pausa (só em SC). Vanilla offline tem;
online não. **Polêmico** — leaderboard pushers vão adorar, hardcore
purists vão odiar. Toggle por difficulty ou só fora de GR.

### 10.9 Bug Report In-Game ★ S [Custom]
`/bug <descrição>` → server salva em DB com snapshot (loc, char, party).
Admin lê em painel. Reduz spam de Discord.

### 10.10 Idle Kick Preview ★ S [Custom]
"Kick em 5 min se idle." Aviso 1 min antes. Default 30min. Reduz lag de
chars AFK em town.

---

## 11. Hardcore-específico

### 11.1 Confirm Town Portal Risk ★★ S [Custom]
HC + HP < 30% → TP cast leva 8s (em vez de 5). Player aprende a TP cedo.
**Salva vidas.**

### 11.2 Death Audit Log ★★ S [Custom]
HC death loga: HP, gear durability, recent buffs. Player vê em web admin
panel "por que morri no GR45 ontem". (4.1 é UI in-game; 11.2 é log DB.)

### 11.3 HC Banner of Honor ★ S [Custom]
HC chars que atingiram paragon X têm banner especial visível em town +
ranking de "longest-lived char".

### 11.4 Soulkeeper / Death Buff ★★ M [Custom]
Char HC que morre dropa "Soul" item. Próximo char do mesmo player que
pegar tem bônus de XP por 10h. Não-vanilla mas QoL para HC.

---

## 12. Misc / Quick Wins

### 12.1 `/timer` Command ★ S [Custom]
Inicia timer pessoal (rifts speedrun). Server tracks, mostra ao parar.

### 12.2 Auto-Save mais agressivo ★ S [Já tem]
[QuestConfig](src/DiIiS-NA/D3-GameServer/GameModsConfig.cs) tem `AutoSave`
flag. Confere que está salvando inventory/gold/paragon junto.

### 12.3 Crash Recovery ★★ M [Custom]
Client crash em rift → reconnect retorna no mesmo lugar (não no town).
Server segura o `World` por 60s.

### 12.4 Anti-Logout Penalty ★ S [Custom]
Quit em combate? Vanilla espera 10s. Encurtar para 3s ou cancelar
durante boss-fight (pode ser exploited — pensa bem).

### 12.5 Bigger Kanai Cube Buff Timer Display ★ S [Custom]
Buff de cube/altar pequenos no canto. Maior, com tempo numérico (4.7).

### 12.6 Show Affix Tier on Items ★ S [Custom]
"+650 Strength (rolled 95% of max)". Player aprende a reconhecer rolls
ruins sem decorar tabela.

### 12.7 Confirm Salvage de Ancient/Primal ★★ S [Vanilla]
Vanilla pede confirmação ao salvage de ancient. Confere que está ligado
e estendido para Primal.

### 12.8 Convert Wallet/Currency ★ S [Custom]
Tela "convert 100 Death's Breath em 1 Forgotten Soul" sem ir até cube.

### 12.9 Welcome Message ★ S [Custom]
Primeiro login do dia: chat privado com "bem-vindo de volta, evento X
ativo, 12 jogadores online, top GR da semana é Y". Hook em
[Account.cs](src/DiIiS-NA/BGS-Server/AccountsSystem/Account.cs).

### 12.10 Auto-Identify After Combat ★ S [Custom]
Saiu de combat por 10s + tem unidentified → identifica todos
automaticamente. Reduz click final do farm loop. Combina com 2.3.

---

## Priorização sugerida

Top 10 que geram **maior diferença percebida por menor esforço** (ordem
de impacto):

1. **2.1 + 2.2 Auto-Pickup gold/mats** — sentido no primeiro minuto
2. **1.1 Stash maior default** — sentido no primeiro dia
3. **1.3 Inventory Sort Button** — sentido toda sessão
4. **2.3 Identify All** — economiza 30s por farm loop
5. **3.1 Bulk Salvage por Quality** — economiza ~1 min por town visit
6. **9.1 Stash Compartilhada** (se ainda não está) — habilita re-rolling chars
7. **6.1 Gear Loadout Slots** — feature que segura player no end-game
8. **4.1 Death Recap** — em HC vira essencial; em SC ajuda a aprender
9. **5.5/5.6 Skip Cinematics + Dialogue** — quem joga 2nd char vai amar
10. **11.1 Confirm TP em low HP (HC)** — salva vidas literalmente

Esses 10 cobrem 80% da percepção "o servidor é gostoso de jogar".

---

## Anti-padrões — QoL que NÃO recomendo

- **Auto-aim / auto-skill**: em ARPG mata o jogo. Não entra mesmo se pedido.
- **Loot 100% personalizado por player** (smart drop "só sai item da minha
  classe"): players gostam de **trade**, e a serotonina de drop "errado"
  é parte do farm. Filter sim, replace não.
- **Auto-kill mobs out of range**: vira AFK farming.
- **Skip rifts**: já tem `NephalemRift.AutoFinish` em
  [GameModsConfig.cs:402](src/DiIiS-NA/D3-GameServer/GameModsConfig.cs:402)
  — usar com cuidado, vira P2W vibe.
- **UI changes que escondem mobs**: alguns mods de outros jogos fazem
  isso. Não vale.
- **Quick respec na hora do boss**: em vanilla espera-se hot-swap só fora
  de combat. Manter.
- **Gear scaling automático**: legendaries auto-rolam para o ilvl atual
  do char. Mata economy. Não.

QoL deve **reduzir fricção**, nunca **trocar gameplay por convenience**.
A linha está em: o player faria isso manual se tivesse paciência? Se sim,
QoL legítimo. Se não (auto-aim, auto-kill), vira cheat.
