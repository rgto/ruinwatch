# Salvage do Ferreiro Haedrig Eamon — implementação técnica

Doc pro programador/admin. Pra explicação simples pros players, ver
[`ferreiro-savage-site.md`](ferreiro-savage-site.md).

## Sumário

| Subsistema | Arquivo principal |
|---|---|
| Actor handler do NPC | [`Blacksmith.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Artisans/Blacksmith.cs) (~35 linhas, só wrapper) |
| Lógica de salvage (single + bulk) | [`Inventory.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Inventory.cs) (linhas 1404-1759) |
| Constantes hardcoded | `Inventory.cs` linhas 39-41 |
| Multiplier configurável | [`GameModsConfig.cs`](../../src/DiIiS-NA/D3-GameServer/GameModsConfig.cs) (`SalvageConfig`) |
| JSON | [`config.mods.json`](../../src/DiIiS-NA/config.mods.json) `Salvage.Multiplier` |
| Achievement criteria | [`AchievementManager.CheckSalvageItemCriteria`](../../src/DiIiS-NA/D3-GameServer/AchievementSystem/AchievementManager.cs) (linha 518) |

> **Observação importante:** o nome canônico do NPC é **Haedrig Eamon**
> (não "Headrig"). Actor SNO `_pt_blacksmith` (PT_Blacksmith.acr).

## Pipeline (top-down)

```
Player clica em "Salvage" no UI do Blacksmith
  ↓
Client envia TrySalvageMessage (single item) OU TrySalvageAllMessage (bulk)
  ↓
Inventory.OnReceive (~linha 1139) faz dispatch:
  is TrySalvageMessage      → OnTrySalvageMessage      (linha 1595)
  is TrySalvageAllMessage   → OnTrySalvageAllMessage   (linha 1404)
  ↓
SalvageItem(item) (linha 1466) — lógica core para 1 item
  ↓
1. Determina rewardName por (ItemLevel, Quality_Level)
2. Cook reward item via ItemGenerator.Cook(_owner, rewardName)
3. Aplica ScaleSalvageAmount(...) baseado em Salvage.Multiplier
4. Incrementa GameAccount.CraftItem1/2/3/5 ou PrimordialAshes
5. Devolve gemas socketadas se houver (FirstGem/SecondGem/ThirdGem)
6. Remove item do inventory
7. Envia SalvageResultsMessage de volta pro client
8. Grant achievements (CheckSalvageItemCriteria + GrantCriteria por slot type)
```

## Constants (Inventory.cs:39-41)

```csharp
private const int PrimordialAshesPerPrimalSalvage = 55;   // Primal → 55 ashes
private const int ForgottenSoulsPerLegendarySalvage = 1;  // Legendary normal → 1 soul
private const int ForgottenSoulsPerAncientSalvage = 3;    // Ancient → 3 souls
```

Pra ajustar, mudar esses constants e rebuild. Não é configurável via JSON
hoje (só o multiplier global escala tudo).

## Tabela de rewards por Quality (Season 28 — sistema unificado)

A distinção `ItemLevel < 60` vs `≥ 60` foi **removida**. Materiais legacy
(Common Debris, Exquisite Essence, Iridescent Tear, Fiery Brimstone)
não existem mais no D3 moderno — todo level usa as 3 categorias unificadas:

| Quality Level | Reward (rewardName) | Material |
|---|---|---|
| 1-2 (Common) | `Crafting_AssortedParts_01` | Reusable Parts |
| 3-5 (Magic) | `Crafting_Magic_01` | Arcane Dust |
| 6-8 (Rare) | `Crafting_Rare_01` | Veiled Crystal |
| 9 (Legendary) | `Crafting_Rare_01` (1× crystal) + `Crafting_Legendary_01` (Forgotten Soul) | Veiled Crystal + Forgotten Soul (1×) |
| 9 + Ancient_Rank=1 | + Forgotten Soul (3×) | + 3 Souls |
| 9 + Ancient_Rank=2 (Primal) | (handled separately) | **Primordial Ashes (55×)** |

## Fórmula da quantidade (Season 28 vanilla)

```csharp
int qual = item.Attributes[GameAttributes.Item_Quality_Level];
int count_reward = qual switch
{
    <= 2 => RandomHelper.Next(8, 11), // Common: 8-10 Reusable Parts
    <= 5 => RandomHelper.Next(1, 5),  // Magic:  1-4 Arcane Dust
    _    => 1,                         // Rare/Legendary: 1 Veiled Crystal (fixo)
};
if (item.Attributes[GameAttributes.IsCrafted] == true)
    count_reward /= 4;                              // crafted = 1/4
count_reward = ScaleSalvageAmount(count_reward);    // aplica Salvage.Multiplier
```

`RandomHelper.Next(min, max)` segue `Random.Next` semantics — `max` exclusive.

| Quality Level | Quantidade vanilla | Material |
|---|---|---|
| Common (1-2) | **8-10** | Reusable Parts |
| Magic (3-5) | **1-4** | Arcane Dust |
| Rare (6-8) | **1** (fixo) | Veiled Crystal |
| Legendary (9) | **1 Veiled Crystal extra** + Forgotten Soul (block separado) | — |

> ⚠️ Diferença vs vanilla puro: legendaries dropam 1 Veiled Crystal extra
> + 1 Forgotten Soul. Vanilla D3 normal só dá Forgotten Soul (sem o crystal
> extra). Mantemos por compatibilidade — usuário pode preferir trocar
> o switch case `_ => 1` pra `_ => qual > 8 ? 0 : 1` se quiser fidelidade
> 100%.

## Salvage Bulk (TrySalvageAllMessage)

[`OnTrySalvageAllMessage`](../../src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Inventory.cs#L1404):

3 modes (`SalvageType` enum from client):
- **`SalvageType=0`** (Common) — item.Quality < 3, **EXCLUI** items cujo nome
  contém: `potion`, `gem`, `book`, `plan`, `key`, `horadric`, `dye`
- **`SalvageType=1`** (Magic) — item.Quality entre 3 e 5
- **`SalvageType=2`** (Rare) — item.Quality entre 6 e 8

> ⚠️ **Não tem `SalvageType=3` (Legendary bulk).** Pra salvageAR legendaries
> em massa, player precisa salvageAR um por um (single Salvage). Vanilla D3
> tem essa opção — falta implementar aqui.

## Configuração JSON

```json
"Salvage": {
  "_Multiplier": "Multiplicador de toda reciclagem/salvage. 1.0 = vanilla.",
  "Multiplier": 1.0
}
```

| Campo | Default | Range | O que faz |
|---|---|---|---|
| `Multiplier` | 1.0 (clamped 1-100) | 1.0-100.0 | Multiplica TODOS os rewards de salvage |

`!game reload-mods` aplica sem restart.

## Como Player abre o Salvage UI

1. Player chega no Hub (Tristram, Bastion's Keep, Westmarch)
2. Vai até o Blacksmith NPC (PT_Blacksmith)
3. `Blacksmith.Reveal` (linha 26): só revela se `BlacksmithUnlocked == true`
   OU está em `CurrentAct == 3000` (= Hub)
4. Player clica → `OnCraft` é chamado, set `CurrentArtisan = Blacksmith`
5. Client abre o UI do Blacksmith (Craft / Salvage tabs)

`BlacksmithUnlocked` é setado quando player completa o achievement **74987243307766**
(linha 327 do Player.cs) — geralmente após primeira interação com o Blacksmith
no Act 1.

## Achievements concedidos por Salvage

[`Inventory.cs:1561-1568`](../../src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Inventory.cs#L1561-L1568):

| Item type | Criteria ID |
|---|---|
| Weapon | 74987243307733 |
| Armor | 74987243307734 |
| Amulet | 74987243307735 |
| Ring | 74987243309909 |

Plus criteria checked via `CheckSalvageItemCriteria(reward.GBID)` (achievements
por receber X de cada material).

## Limitações / Bugs conhecidos

1. **Sem opção "Salvage All Legendary" no UI** — TrySalvageAll só roda
   q<3, q=3-5, q=6-8 (sem q=9)
2. **Crafted items dão 1/4 do material** (linha 1683 / 1684) — diferente
   do vanilla D3 (que dá 100%). Não bugado tecnicamente, é decisão do
   server pra desincentivar craft-then-salvage farming
3. **Equipped items não podem ser salvage'dos** (filtro intencional pra
   evitar players acidentalmente perderem gear equipada)
4. **Items Legendary q=9 dão 1 Veiled Crystal extra** além do Forgotten
   Soul. Vanilla D3 puro só dá Forgotten Soul. Mantemos o crystal extra
   por escolha de design — pra fidelidade 100% trocar o switch case
   `_ => 1` pra `_ => qual > 8 ? 0 : 1`

### Bugs corrigidos em 2026-05-03 (Season 28 update)

- ❌ ~~Quantidades altíssimas (Common 9-36, Magic 6-24, Rare 3-12, Leg 1-4)~~
  → Agora vanilla Season 28 (Common 8-10, Magic 1-4, Rare/Leg 1)
- ❌ ~~Distinção `ItemLevel < 60` vs `≥ 60`~~ → Removida (sistema unificado)
- ❌ ~~Materiais legacy (Common Debris, Exquisite Essence, Iridescent Tear,
  Fiery Brimstone) listados nos comentários~~ → Removidos; só Reusable Parts,
  Arcane Dust, Veiled Crystal, Forgotten Soul, Primordial Ashes
- ❌ ~~Brimstone tinha 0.1% chance random pra non-legendary~~
  (`FastRandom.Instance.Next(1, 1000) == 1`) → Removido. Forgotten Soul só
  pra q>8 agora

## Como TESTAR

### Smoke test single salvage

1. Subir server, player level 70
2. Equip qualquer item legendary (que NÃO ancient/primal)
3. Tirar do equip, jogar no inventory
4. Abrir Blacksmith, escolher Salvage → clicar no item
5. Esperado: **1× Forgotten Soul + 1× Veiled Crystal** (com `Multiplier=1.0`)

### Smoke test outras qualities

| Quality | Esperado @ Multiplier=1.0 |
|---|---|
| Common | 8-10 Reusable Parts |
| Magic | 1-4 Arcane Dust |
| Rare | 1 Veiled Crystal |
| Legendary | 1 Veiled Crystal + 1 Forgotten Soul |
| Ancient | 1 Veiled Crystal + 3 Forgotten Souls |
| Primal | 55 Primordial Ashes |

### Smoke test salvage all

1. Encher inventory com items magic+rare (lvl 70)
2. Blacksmith → Salvage → Tab Magic → "Salvage All"
3. Esperado: todos magic items somem, materiais aparecem

### Sanity test Primal

1. Cheat-spawn ou achar um Primal Ancient legendary
2. Salvage individual
3. Esperado: 55 Primordial Ashes (com Multiplier=1.0)

## Como ajustar

### Mudar quantidade base de Forgotten Souls por Ancient

Em [`Inventory.cs:41`](../../src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Inventory.cs#L41):
```csharp
private const int ForgottenSoulsPerAncientSalvage = 3;  // ← muda aqui
```

Rebuild necessário (não é config dinâmica).

### Mudar multiplier global em runtime

Editar `config.mods.json`:
```json
"Salvage": { "Multiplier": 5.0 }
```

E `!game reload-mods` no chat.

### Adicionar "Salvage All Legendary" (TODO)

Adicionar `case 3:` em [`OnTrySalvageAllMessage`](../../src/DiIiS-NA/D3-GameServer/GSSystem/PlayerSystem/Inventory.cs#L1404):
```csharp
case 3:
    foreach (var item in GetBackPackItems())
        if (item.Attributes[GameAttributes.Item_Quality_Level] == 9
            && item.Attributes[GameAttributes.Ancient_Rank] != 2)  // skip primals
        {
            last_item_gbid = item.GBHandle.GBID;
            last_item_quality = 9;
            count_reward += SalvageItem(item);
        }
    break;
```

E o gbidNewItems precisa apontar pra Forgotten Soul GBID.

## Roadmap

### Concluído (2026-05-03 — Season 28 update)
- [x] Quantidades vanilla Season 28 (8-10/1-4/1)
- [x] Sistema unificado moderno (sem distinção level <60 vs ≥60)
- [x] Removidos materiais legacy (Brimstone/Common Debris/etc.)
- [x] Removida 0.1% chance random de Forgotten Soul em q<9

### Pendente
- [ ] Adicionar `case 3` em `OnTrySalvageAllMessage` (bulk legendary salvage)
- [ ] Considerar não dividir crafted items por 4 (vanilla D3 não faz isso)
- [ ] Expor `ForgottenSoulsPerLegendary/Ancient/Primordial` em SalvageConfig (sem rebuild)
- [ ] Implementar Enchant + Reforge + Transmog (tabs do Blacksmith ainda não implementadas)
- [ ] Opção pra fidelidade 100% legendary: case `_ => qual > 8 ? 0 : 1` removendo crystal extra
