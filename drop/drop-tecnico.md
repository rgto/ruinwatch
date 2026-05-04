# Drop rate de Legendaries / Ancients / Primals — implementação técnica

Doc pro programador/admin. Pra explicação simples pros players, ver
[`drop-site.md`](drop-site.md).

Implementação fiel ao **Diablo III Reaper of Souls — Season 28**.

## Sumário

| Subsistema | Arquivo |
|---|---|
| `LootSource` enum | [`LootSource.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/DataDriven/Loot/LootSource.cs) |
| Roll Ancient/Primal | [`AncientPrimalRoller.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/DataDriven/Loot/AncientPrimalRoller.cs) |
| Aplicar promoção (rank + multiplier) | [`AncientPrimalPromoter.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/DataDriven/Loot/AncientPrimalPromoter.cs) |
| Hook em criação de items (TC path) | [`DataDrivenDropAdapter.EmitOneRequest`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/DataDrivenDropAdapter.cs#L153) |
| Hook em SpawnRandomEquip | [`World.SpawnRandomEquip`](../../src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/World.cs#L848) (já chama `TryPromote` automaticamente) |
| Difficulty multiplier no drop rate | [`DataDrivenDropAdapter.ComputeProbabilityMultiplier`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/DataDrivenDropAdapter.cs) |
| Gold Find override | [`Game.cs:1310-1330`](../../src/DiIiS-NA/D3-GameServer/GSSystem/GameSystem/Game.cs#L1310) |
| Altar Warning (Primal duplication) | [`DataDrivenDropAdapter.cs:165`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/DataDrivenDropAdapter.cs#L165) |
| Configs | [`AncientDropConfig`](../../src/DiIiS-NA/D3-GameServer/GameModsConfig.cs) + [`LootDifficultyConfig`](../../src/DiIiS-NA/D3-GameServer/GameModsConfig.cs) |

## Arquitetura — 2 sistemas separados

**1. Drop quality roll** (Ancient/Primal) — **FLAT**, não escala com difficulty

**2. Drop quantity scaling** (volume de legs) — escala com difficulty via `LootDifficultyConfig`

São desacoplados de propósito (vanilla retail). T16 dropa 90× mais legs,
mas cada leg ainda tem só 10%/0.25% de virar Ancient/Primal.

## Pipeline (top-down)

```
Item criado via ItemGenerator.GenerateRandomEquip OR SpawnRandomEquip
    ↓
World.SpawnRandomEquip chama:
    GameData.AncientPromoter.TryPromote(item, Game.Difficulty, rng)
    ↓
AncientPromoter checa se é legendary (quality == Legendary/Set/Special/Unique)
    ↓
AncientPrimalRoller.Roll(LootSource source, bool hasGR70, rng):
    if source == CubeNilfur: return Normal  ← hardcoded vanilla
    if !cfg.Enabled: return Normal
    
    bool primalAllowed = !cfg.RequireGR70ForPrimal || hasGR70
    double roll = rng.NextDouble()
    
    if (primalAllowed AND roll <= cfg.PrimalChance) return Primal   ← 0.25%
    if (roll <= cfg.AncientChance) return Ancient                     ← 10%
    return Normal
```

## Algoritmo (replicação exata do retail D3)

```csharp
public Rank Roll(LootSource source, bool hasClearedGR70Solo, System.Random rng)
{
    var cfg = GameModsConfig.Instance.Items.Loot.Ancient;
    if (!cfg.Enabled) return Rank.Normal;

    // Cube Nilfur (Convert Set Item) NUNCA promove — vanilla
    if (source == LootSource.CubeNilfur) return Rank.Normal;

    bool primalAllowed = !cfg.RequireGR70ForPrimal || hasClearedGR70Solo;
    double roll = rng.NextDouble();

    // Primal: subset de Ancient (roll <= 0.0025 ⊂ roll <= 0.10)
    if (primalAllowed && cfg.PrimalChance > 0f && roll <= cfg.PrimalChance)
        return Rank.Primal;

    // Ancient: roll <= 0.10. Se Primal não permitido mas roll caiu em
    // [0..0.0025], item ainda vira Ancient (fall-through).
    if (cfg.AncientChance > 0f && roll <= cfg.AncientChance)
        return Rank.Ancient;

    return Rank.Normal;
}
```

> ⚠️ **Importante:** Primal é **subset** de Ancient (não rolls separados).
> Um único `roll` testa em cascata: 0..0.0025 = Primal, 0..0.10 = Ancient.
> Isso significa que se Primal "fail" por GR70 lock, o item AINDA vira
> Ancient (fall-through natural).

## LootSource enum — origens diferentes têm regras diferentes

| LootSource | Pode Ancient? | Pode Primal? | Notas |
|---|---|---|---|
| `World` | ✅ 10% | ✅ 0.25% | Drops físicos (monster/chest/Greed/Goblin/boss) |
| `Kadala` | ✅ 10% | ✅ 0.25% | Items via Blood Shards |
| `CubeNilfur` | ❌ 0% | ❌ 0% | Convert Set Item — hardcoded vanilla |
| `CubeReforge` | ✅ 10% | ✅ 0.25% | Reforge Legendary recipe |
| `CubeOther` | ✅ 10% | ✅ 0.25% | Hope of Cain, Law of Kulle, etc. |

## Configs JSON

```json
"Items": {
  "Loot": {
    "Ancient": {
      "Enabled": true,
      "AncientChance": 0.10,
      "PrimalChance": 0.0025,
      "RequireGR70ForPrimal": true,
      "HasClearedGR70SoloDefault": false,
      "AncientStatMultiplier": 1.30,
      "PrimalStatMultiplier": 1.30
    },
    "Difficulty": {
      "UseOverrides": true,
      "Tiers": {
        "0":  { "GoldFindBonus": 0.00, "LegendaryMultiplier": 1.00 },
        ...
        "19": { "GoldFindBonus": 70.00, "LegendaryMultiplier": 90.00 }
      }
    }
  }
}
```

| Campo | Default | O que faz |
|---|---|---|
| `Ancient.Enabled` | true | Master switch — false desliga TUDO (Ancient + Primal) |
| `Ancient.AncientChance` | 0.10 | Chance flat de Ancient pra todo legendary |
| `Ancient.PrimalChance` | 0.0025 | Chance flat de Primal (subset do Ancient roll) |
| `Ancient.RequireGR70ForPrimal` | true | Se true, Primal precisa GR70 unlock account-wide |
| `Ancient.HasClearedGR70SoloDefault` | false | Default global usado quando caller não passa flag explicito |
| `Ancient.AncientStatMultiplier` | 1.30 | Multiplica WeaponDamage/Armor quando Ancient |
| `Ancient.PrimalStatMultiplier` | **1.30** | **MESMO valor de Ancient** (vanilla — Primal NÃO é 1.50×, compartilha cap) |
| `Difficulty.UseOverrides` | true | Se false, usa CASC HandicapLevels.gam vanilla |
| `Difficulty.Tiers[N].GoldFindBonus` | tabela retail | Bônus % de gold por difficulty |
| `Difficulty.Tiers[N].LegendaryMultiplier` | tabela retail | Multiplica chance de legendary drop |

`!game reload-mods` aplica sem restart.

## Tabela Difficulty — valores Diablo 3 Season 28 retail

| Difficulty index | Difficulty | GoldFindBonus | LegendaryMultiplier |
|---|---|---|---|
| 0 | Normal | 0.00 | 1.00× |
| 1 | Hard | 0.75 (+75%) | 1.15× |
| 2 | Expert | 1.50 (+150%) | 1.33× |
| 3 | Master | 2.00 (+200%) | 1.75× |
| 4 | T1 | 3.00 (+300%) | 2.00× |
| 5 | T2 | 4.00 (+400%) | 2.50× |
| 6 | T3 | 5.50 (+550%) | 3.50× |
| 7 | T4 | 8.00 (+800%) | 4.80× |
| 8 | T5 | 11.50 (+1150%) | 7.00× |
| 9 | T6 | 16.00 (+1600%) | 10.00× |
| 10 | T7 | 18.50 (+1850%) | 12.00× |
| 11 | T8 | 21.50 (+2150%) | 15.00× |
| 12 | T9 | 25.00 (+2500%) | 20.00× |
| 13 | T10 | 30.00 (+3000%) | 26.00× |
| 14 | T11 | 35.00 (+3500%) | 33.00× |
| 15 | T12 | 41.00 (+4100%) | 41.00× |
| 16 | T13 | 48.00 (+4800%) | 52.00× |
| 17 | T14 | 54.00 (+5400%) | 63.00× |
| 18 | T15 | 61.00 (+6100%) | 75.00× |
| 19 | T16 | 70.00 (+7000%) | **90.00×** |

## Onde o LegendaryMultiplier é aplicado

[`DataDrivenDropAdapter.ComputeProbabilityMultiplier`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/DataDrivenDropAdapter.cs):

```csharp
private static double ComputeProbabilityMultiplier(Player viewer)
{
    var rateDrop = GameModsConfig.Instance.Rate.Drop;
    if (rateDrop <= 0f) rateDrop = 1f;
    var magicFind = viewer != null ? (1f + viewer.Attributes[GameAttributes.Magic_Find]) : 1f;

    int difficulty = viewer?.World?.Game?.Difficulty ?? 0;
    var legMult = GameModsConfig.Instance.Items.Loot.Difficulty.GetTier(difficulty).LegendaryMultiplier;
    if (legMult <= 0f) legMult = 1f;

    return rateDrop * magicFind * legMult;
}
```

Esse multiplier é usado pelo `TreasureClassResolver` como "evaluations
per fire" — N drops por TC roll. T16 = 90× = evaluations 90× maior =
~90× mais drops.

## Onde o GoldFindBonus é aplicado

[`Game.cs:1310-1330`](../../src/DiIiS-NA/D3-GameServer/GSSystem/GameSystem/Game.cs#L1310):

```csharp
var lootDiffCfg = GameModsConfig.Instance.Items.Loot.Difficulty;
float goldFindBonus = lootDiffCfg.UseOverrides
    ? lootDiffCfg.GetTier(diff).GoldFindBonus
    : handicapLevels.HandicapLevelTables[diff].GoldMod;
GoldModifier = (1f + goldFindBonus * GameModsConfig.Instance.Rate.Gold);
```

Quando `UseOverrides=true`, sobrescreve o valor do CASC `HandicapLevels.gam`.
Quando false, usa o vanilla (que pode estar diferente da Season 28).

## Multiplier de stats (Ancient/Primal)

[`AncientPrimalPromoter.ApplyStatMultiplier`](../../src/DiIiS-NA/D3-GameServer/GSSystem/DataDriven/Loot/AncientPrimalPromoter.cs):

```csharp
item.Attributes[GameAttributes.Damage_Weapon_Min, 0]   *= multiplier;
item.Attributes[GameAttributes.Damage_Weapon_Delta, 0] *= multiplier;
// Attacks-per-second NÃO escala (vanilla — speed é speed)
item.Attributes[GameAttributes.Armor_Item] *= multiplier;
```

| Rank | Stat Multiplier (default) | Affixes secundários |
|---|---|---|
| Normal Legendary | ×1.0 | Random rolls |
| **Ancient** | ×1.30 (`AncientStatMultiplier`) | Random rolls |
| **Primal** | **×1.30** (`PrimalStatMultiplier` — MESMO de Ancient) | **MAX** (forced via `Item_Was_Primalized` flag, AffixGenerator detecta) |

> ⚠️ Stats que escalam: WeaponDamageMin, WeaponDamageDelta, Armor.
> Stats que NÃO escalam: AttacksPerSecond (speed), affixes secundários.
> Pra Primal forçar affixes ao max, AffixGenerator precisa detectar a
> flag `Item_Was_Primalized` (sets via Promoter linha 56).

### Visual feedback no client

- Ancient (Rank=1): aura **laranja-dourada** + texto "Ancient" no tooltip
- Primal (Rank=2): aura **VERMELHA** + texto "Primal Ancient"
  - Requer `Item_Was_Primalized` flag setado (linha 57 do Promoter)

## Fontes de legendary drop — quem chama TryPromote?

| Fonte | Onde está | Chama TryPromote? |
|---|---|---|
| Monster kills | `DeathPayload` → `DataDrivenDropAdapter.TrySpawnLoot` → `EmitOneRequest` | ✅ Sim |
| Chest drops via TC | `LootContainer.OnTargeted` → `DataDrivenDropAdapter.TrySpawnLootFromActorTags` | ✅ Sim |
| Chest drops via Opção C | `LootContainer.SpawnEquipWithOfficialDistribution` → `World.SpawnRandomEquip` | ✅ Sim (via SpawnRandomEquip) |
| Greed boss | `SpecialMonsterDrops.TryGreedDrops` → `World.SpawnRandomEquip` | ✅ Sim (via SpawnRandomEquip) |
| Goblin variants | `SpecialMonsterDrops.TryGoblinVariantDrops` → `World.SpawnRandomEquip` | ✅ Sim (via SpawnRandomEquip) |
| Kanai's Cube recipes | `HopeOfCainRecipe`, `LawOfKulleRecipe` etc. | ✅ Sim (chamada explícita) |
| Kadala | `Kadala.OnRequestBuyItem` → `RollFromKadalaTable` → `CookFromDefinition` + `TryPromote(LootSource.Kadala)` | ✅ **Sim** (vanilla S28: Ancient 10% + Primal 0.25% via Blood Shards) |

## Mecânica especial — Altar of Rites Primal Duplication

Implementado em **2 lugares** pra cobrir TODOS os paths de drop:

### Path 1 — TC tree resolution
[`DataDrivenDropAdapter.cs:165-185`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/DataDrivenDropAdapter.cs#L165) — drops via TreasureClass quando MPQ TC data existe.

### Path 2 — SpawnRandomEquip (cobre TUDO o resto)
[`World.cs:SpawnRandomEquip`](../../src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/World.cs) — Greed, Goblin variants, Chest Opção-C, Cube recipes que vão por aqui.

Bloco de duplicação (idêntico nos 2 lugares):

```csharp
const int ANCIENT_RANK_PRIMAL = 2;
if (item.Attributes[GameAttributes.Ancient_Rank] == ANCIENT_RANK_PRIMAL
    && AltarNodeEffects.HasUnlocked(player, "Warning"))
{
    var bonus = ItemGenerator.GenerateRandomEquip(...);
    if (bonus != null)
    {
        GameData.AncientPromoter.TryPromote(bonus, Game.Difficulty, rng);
        bonus.Attributes[GameAttributes.Ancient_Rank] = ANCIENT_RANK_PRIMAL;
        bonus.Attributes[GameAttributes.Item_Was_Primalized] = true;
        player.GroundItems[bonus.GlobalID] = bonus;
        DropItem(source, null, bonus);
    }
}
```

### Gates checados (encadeados)

1. **Item dropado é Primal** (`Ancient_Rank == 2`)
2. **Player tem Warning unlocked** — `AltarNodeEffects.HasUnlocked(player, "Warning")`
   busca **account-wide** via `Player.Toon.GameAccount.UnlockedAltarNodes`
   (Field0=29 = "Warning")

### Per-player no party

Só ganha o duplicate o player que tem o seal. Em party com 4 e 2 com Warning:
- 2 ganham 2× Primal (item original + duplicate)
- 2 ganham 1× Primal (só o original)

### Cobertura por fonte de drop

| Fonte de drop | Path usado | Duplica Primal com Warning? |
|---|---|---|
| Monstros (com TC válido) | `EmitOneRequest` | ✅ |
| Monstros (fallback) | `SpawnRandomEquip` | ✅ |
| Chests (TC válido) | `EmitOneRequest` | ✅ |
| Chests Opção-C (Crown, etc) | `SpawnRandomEquip` | ✅ |
| **Greed boss** | `SpawnRandomEquip` (via SpecialMonsterDrops) | ✅ |
| **Goblin variants** | `SpawnRandomEquip` (via SpecialMonsterDrops) | ✅ |
| Cube recipes | varia | ✅ se passar por SpawnRandomEquip |
| Kadala | `CookFromDefinition` + TryPromote direto | ❌ (Kadala promove a Primal mas NÃO duplica — vanilla S28: drop físico no chão only) |

## Como TESTAR

### Smoke test Ancient/Primal flat

1. Subir server, player level 70
2. Setar difficulty Normal (`!game difficulty 0`)
3. Drop 1000 legendaries (qualquer fonte)
4. Esperado: ~100 Ancients (10%), ~2-3 Primals (0.25%) — **se GR70 unlocked**

5. Repetir em T16 (`!game difficulty 19`)
6. Esperado: **mesma proporção** (~10% Ancient, ~0.25% Primal) — só
   demora muito menos pelo volume

### Smoke test GR70 gate

**Cenário A — flag global (sem account-flag setado):**
1. Setar `HasClearedGR70SoloDefault: false` em config (default)
2. Drop 1000 legendaries em qualquer toon novo (sem GR70 limpa)
3. Esperado: ~100 Ancients (incluindo "primal failed" que viram Ancient)
4. **0 Primals**
5. Setar `HasClearedGR70SoloDefault: true`, reload-mods, repetir
6. Esperado: ~99 Ancients + ~2-3 Primals

**Cenário B — flag per-account (vanilla S28 oficial):**
1. `HasClearedGR70SoloDefault: false` (default)
2. `!gr70` no toon SC → confirma `SC: locked (active)`
3. Matar Rift Guardian em GR70+ solo
4. Log emite `[GR70-UNLOCK] <toon> completed GR70 solo - Primal unlocked account-wide.`
5. `!gr70` → agora `SC: UNLOCKED (active)`
6. Drop 1000 legendaries → ~2-3 Primals aparecem
7. Trocar pra HC: `!gr70` → `HC: locked (active)` (track separado, vanilla)
8. Admin pode forçar via `!gr70 grant hc` se quiser pular o teste em HC

### Smoke test difficulty multiplier

1. Matar 100 elites em Normal — contar legendaries
2. Matar 100 elites em T16 — contar legendaries
3. Esperado: T16 dropa ~90× mais

### Sanity check stat multiplier

1. Drop um Ancient weapon
2. Comparar `Damage_Weapon_Min` com versão Normal do mesmo item
3. Ancient deve ser ~30% maior. Primal MESMO valor de Ancient (não +50%)

## Limitações conhecidas

1. **Cube recipes não passam LootSource explícito** — usam o overload
   antigo que assume `LootSource.World`. Pra Cube Nilfur respeitar o
   "never promote", precisa atualizar `HopeOfCainRecipe` etc. com
   `TryPromote(item, LootSource.CubeNilfur/Reforge/Other, hasGR70, rng)`.

## Roadmap

### Concluído
- [x] Refator AncientPrimalRoller pra flat chances (10% / 0.25%)
- [x] LootSource enum (World/Kadala/CubeNilfur/CubeReforge/CubeOther)
- [x] GR70 gate config (RequireGR70ForPrimal + HasClearedGR70SoloDefault)
- [x] Primal stat = Ancient stat (1.30, não 1.50)
- [x] LootDifficultyConfig com tabela Season 28 retail (T1=2x..T16=90x)
- [x] LegendaryMultiplier aplicado em ComputeProbabilityMultiplier
- [x] GoldFindBonus override aplicado em Game.GoldModifier
- [x] **Kadala promote** com LootSource.Kadala (10% Ancient + 0.25% Primal vanilla)
- [x] **Altar Warning duplication em SpawnRandomEquip** (cobre Greed/Goblin/Chest/Cube paths)
- [x] **HasClearedGR70Solo per-account** — campo persistente em `DBGameAccount`
  (HC + SC tracks separados), hook em `DeathPayload` quando Rift Guardian
  morre com `tier >= 70 && Players.Count == 1`, fallback `HasClearedGR70SoloDefault`
  permanece pro caso da config querer liberar geral. Admin pode inspecionar/
  override via `!gr70 [grant|revoke] [hc|sc]`.
  - Schema: 2 colunas `hasclearedgr70solo` / `hardhasclearedgr70solo` em
    `public.game_accounts` (boolean, NOT NULL, default `false`).
  - **Fresh install** (volume Postgres limpo): `db/initdb/dump.sql` já
    cria as colunas — nada manual a fazer.
  - **DB existente** (atualização): rodar uma vez (idempotente):
    ```
    docker exec -i diiis-274-db psql -U postgres -d diablo \
      < db/migrations/2026-05-03_add_gr70_solo_unlock.sql
    ```
  - Mapper NHibernate: `DBGameAccountMapper.Map(...).Not.Nullable().Default("false")`.

### Pendente
- [ ] Cube recipes — passar LootSource explícito (Nilfur/Reforge/Other)
- [ ] AffixGenerator detecta `Item_Was_Primalized` e força max rolls
  (verificar se já está integrado)

## Histórico

**Antes (per-difficulty scaling):**
- AncientChanceByDifficulty[19] = 0.42 (T16 = 42%)
- PrimalChanceByDifficulty[19] = 0.025 (T16 = 2.5%, gated >=T10)
- Não escalava drops gerais com difficulty
- Não tinha LootSource — tudo era tratado igual

**Agora (Season 28 vanilla):**
- AncientChance flat 10% (não escala)
- PrimalChance flat 0.25% + GR70 gate (account-wide)
- Cube Nilfur hardcoded never-promote
- LegendaryMultiplier por difficulty (T1=2×, T16=90×) aplicado em DataDrivenDropAdapter
- GoldFindBonus por difficulty (T1=+300%, T16=+7000%) aplicado em Game.GoldModifier
- LootSource enum pra distinguir World/Kadala/CubeNilfur/CubeReforge/CubeOther
