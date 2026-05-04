# Treasure Goblins e Greed — implementação técnica

Doc pro programador/admin. Pra explicação simples pros players, ver
[`globins-site.md`](globins-site.md).

## Sumário

| Subsistema | Arquivo principal |
|---|---|
| Drop logic + scaling | [`SpecialMonsterDrops.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/SpecialMonsterDrops.cs) |
| Hook drops na morte | [`DeathPayload.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/PowerSystem/Payloads/DeathPayload.cs) (~linha 1283) |
| Spawn no mundo | [`WorldGenerator.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/GeneratorsSystem/WorldGenerator.cs) (~linhas 2522, 2622) |
| Pool de SNOs spawnados | [`WorldGenerator.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/GeneratorsSystem/WorldGenerator.cs#L2322) `Goblins` static list |
| Goblin actor handler + minion spawn | [`Goblin.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Goblin.cs) |
| Block goblin em GR | hardcoded em `WorldGenerator.cs` (`world.IsRiftFloor && world.Game.NephalemGreater`) |
| Configs | [`GameModsConfig.cs`](../../src/DiIiS-NA/D3-GameServer/GameModsConfig.cs) (`GreedDropsConfig`, `GoblinDropsConfig`, `GoblinSpawnConfig`) |
| JSON | [`config.mods.json`](../../src/DiIiS-NA/config.mods.json) (`Items.Loot.GreedDrops`/`GoblinDrops`/`GoblinSpawn`) |

## Configs em `config.mods.json`

```json
"Items": {
  "Loot": {
    "GreedDrops": {
      "Multiplier": 1.0,
      "DifficultyScalingFactor": 0.1
    },
    "GoblinDrops": {
      "Multiplier": 1.0,
      "DifficultyScalingFactor": 0.1
    },
    "GoblinSpawn": {
      "Multiplier": 1.0
    }
  }
}
```

| Config | Default | O que faz |
|---|---|---|
| `GreedDrops.Multiplier` | 1.0 | Escala TODOS drops da Greed (Boons + legs + gold) |
| `GreedDrops.DifficultyScalingFactor` | 0.1 | Bônus por difficulty: `effective = M × (1 + factor × Difficulty)` |
| `GoblinDrops.Multiplier` | 1.0 | Escala drops de TODOS os goblin variants |
| `GoblinDrops.DifficultyScalingFactor` | 0.1 | Mesmo escalonamento da Greed |
| `GoblinSpawn.Multiplier` | 1.0 | Escala FREQUÊNCIA de spawn (vanilla = 0.5/floor) |

Reload sem restart: `!game reload-mods` no chat.

## Math — drop scaling

```
effective_count = base × DropsMultiplier × (1 + DifficultyScalingFactor × Game.Difficulty)
```

Difficulty range: `0`=Normal, `1`=Hard, `2`=Expert, `3`=Master, `4..19`=T1..T16.

| Difficulty | scaling (factor=0.1) |
|---|---|
| Normal (0) | 1.0× |
| T1 (4) | 1.4× |
| T6 (9) | 1.9× |
| T13 (16) | 2.6× |
| T16 (19) | 2.9× |

Parte fracional vira chance de +1 (averaging suave). Ex: total=22.7 → 22 garantido + 70% chance de +1.

## Math — spawn frequency

```
expected_goblins_per_floor = 0.5 × GoblinSpawn.Multiplier
```

Por LevelArea elegível (`SpawnGenerator.Spawns[area].CanSpawnGoblin == true`):

| Multiplier | Esperado/floor | Resultado |
|---|---|---|
| 0.0 | 0 | Desliga spawn aleatório |
| 1.0 (default) | 0.5 | Vanilla — 50% chance de 1 |
| 2.0 | 1.0 | ~1 garantido |
| 5.0 | 2.5 | 2-3 goblins |
| 10.0 | 5.0 | 5 goblins |
| 20.0 | 10.0 | 10 goblins |

Parte fracional vira chance de +1 (mesma técnica dos drops).

## Drop profiles por variant

Mapping baseado na descrição da [Diablowiki](https://www.diablowiki.net/index.php?title=Treasure_Goblin)
+ TC SNOs reais extraídos dos `.mon` files.

| ActorSno | Variant | TC SNO | Profile / Drop |
|---|---|---|---|
| `_treasuregoblin_a` (5984) | **Standard** | 51067 | 2 magic + 1 rare + 5 gold + 2 gems + 1 potion |
| `_treasuregoblin_b` (5985) | **Odious Collector** | 129246 | 6 crafting reagents (no gold/gems) |
| `_treasuregoblin_c` (5987) | **Gem Hoarder** | 129262 | 22 gemas stack |
| `_treasuregoblin_d_splitter` (408354) | **Gelatinous Sire** Large | 50997 | 1 gem + spawn 2-3 Mediums |
| `_treasuregoblin_d_splitter_02` (410572) | **Gelatinous Sire** Medium | 50997 | 1 gem + spawn 2-3 Smalls |
| `_treasuregoblin_d_splitter_03` (410574) | **Gelatinous Sire** Small | 410606 | 2 magic + 1 rare + 3 gold + 1 gem (drop real) |
| `_treasuregoblin_e` (408655) | **Rainbow** | 433906 | 1 gem (Whimsy portal em outro sistema) |
| `_treasuregoblin_f` (408989) | **Gilded Baron** | 50997 | 15 gold piles (no items) |
| `_treasuregoblin_g` (391593) | **Malevolent Tormentor** | 95473 | 1 leg + 2 rares + 3 gold |
| `_treasuregoblin_h` (413289) | **Insufferable Miscreant** | 414807 | 3 rares + spawn 2-3 minion goblins (no constructor; minions NÃO dropam loot — bloqueado via `IsMiscreantMinion` no DeathPayload) |
| `_treasuregoblin_i` (428663) | **Blood Thief** | 428665 | 3 stacks Blood Shards (no gold/items) |
| `_treasuregoblin_j` (429161) | **Menagerist** | 429163 | (no-op — vanity pet system não existe) |
| `_treasuregoblin_k` (450993) | **Ascended** | 451061 | 1 random legendary gem |

> ✅ **TC SNOs são reais** (extraídos dos `.mon` via offset 0x03ac).
> Pipeline `DataDrivenDropAdapter.TrySpawnLootFromActorTags` tenta ler primeiro;
> se a TC não tem dado (`.trs` ainda missing no MPQ), cai no profile hardcoded.

## Greed (Realm of Greed boss)

SNOs: `_p1_greed` (378665), `_p1_greed_ancient` (483082).

**Drops base (multiplier=1.0):**
- **1× Boon of the Hoarder** (`Unique_Gem_014_x1`, hash `-1045162197`) — **FIXO, NÃO escala**
- 4× legendaries forçados (`LootManager.Epic`) — escala
- 10× pilhas de gold — escala

> ⚠️ **Boon de propósito NÃO usa `RoundedCount(1, mult)`** — Boon é gem
> lendária Unique-Equipped no D3 (player só pode equipar 1, progressão
> via Urshi). Múltiplas Boons no inventário não fazem sentido.
>
> Implementação em [`SpecialMonsterDrops.TryGreedDrops`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/SpecialMonsterDrops.cs):
> ```csharp
> // SEMPRE 1, NUNCA escala
> target.World.SpawnItem(target, viewer, BOON_OF_THE_HOARDER_GBID);
> ```
>
> **TODO ideal:** verificar se viewer já tem a Boon (inventory + stash) e
> só dropar se NÃO tiver. Por hora, sempre dropa 1 — player descarta/
> salvage se já tiver. Se quiser implementar, scan de
> `_owner.Inventory.GetBackPackItems()` + `Stash.GetItemsByGbid()` por
> hash `-1045162197`.

Legendaries + gold escalam normalmente via
`GreedDrops.Multiplier × (1 + DifficultyScalingFactor × Difficulty)`.

## Mecânicas especiais

### Gelatinous Sire — split server-side

[`SpecialMonsterDrops.TrySpawnSplitGoblins`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/SpecialMonsterDrops.cs):
- Hookado em `DeathPayload.cs` após `TryGoblinVariantDrops`
- **Idempotente** via `HashSet<uint>` por `GlobalID` + `lock` (proteção contra
  o loop de `lootSpawnPlayer` chamar N vezes em party)
- Cache auto-clears quando passa de 1000 entries (não vaza memory)
- Spawna via `World.SpawnMonster(SNO, Vector3D)` com posições aleatórias num
  círculo de raio 2.5-5.0 ao redor do morto
- **Importante:** os goblins spawnados têm HP/AI próprios SERVERSIDE — players
  podem dar dano, eles correm com o brain `MonsterBrain` + `TreasureGoblin_Escape`

### Insufferable Miscreant — minions (anti-exploit)

[`SpecialMonsterDrops.TrySpawnInsufferableMinions`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/SpecialMonsterDrops.cs):
- Hookado no [`Goblin.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Goblin.cs) constructor
- Roda APENAS pra SNO `_treasuregoblin_h`
- Spawna 2-3× `_treasuregoblin_a` (Standard) num círculo de 3-5 ao redor
- **Cada minion é registrado em `_miscreantMinions` HashSet<uint>** (lockado)
- O DeathPayload.cs (linha ~1252) tem `if (SpecialMonsterDrops.IsMiscreantMinion(Target)) continue;`
  no topo do loot loop — pula TODO o pipeline de drops pra esses minions
- Resultado: minions são puro **body-block** (vanilla D3 — Sycophants); player
  precisa focar no Miscreant real pros 3 rares

> 🔒 **Anti-exploit:** sem o IsMiscreantMinion check, players matavam só os
> minions infinitamente em vez do Miscreant principal — cada minion dropava
> drops de Standard goblin. Isso transformaria Miscreant em "spawner infinito
> de loot" que os players "ordenhariam" pra farmar standard goblin loot
> sem custo. Bug crítico em servers de drop alto.

### Por que Boon não escala mas legendaries sim

**Drops únicos (não escalam):**
- Boon of the Hoarder na Greed
- Whimsy portal no Rainbow (não tratado aqui — outro sistema)
- Vanity pet no Menagerist (não implementado)

Esses items são **Unique-Equipped** ou **eventos**, não "loot empilhável".
Múltiplas cópias não fazem sentido na economia do jogo.

**Drops escaláveis (afetam todos os outros):**
- Drops base do Goblin (gold + gem padrão do path principal)
- Drops específicos do profile (gemas do Hoarder, gold do Baron, etc.)
- Drops de Greed além da Boon (legendaries + gold piles)

Escalonamento:
```
effective_count = base × Multiplier × (1 + DifficultyScalingFactor × Game.Difficulty)
```

### Spawn em Greater Rift — bloqueado

```csharp
bool blockGoblinForGR = world.IsRiftFloor && world.Game.NephalemGreater;
if (!blockGoblinForGR && ...)
```

Hardcoded em `WorldGenerator.cs` (ambos branches DRLG e LevelArea). NÃO é
configurável — é regra vanilla D3 que não deve quebrar.

### Hardcore mode = vaca

```csharp
if (world.Game.IsHardcore) randomGoblin = new SNOHandle(3852);  // _cow_a
```

Easter egg D2 — em hardcore, em vez de goblin spawna `_cow_a` (vaca).
Hardcoded, não tem config.

## Pool de SNOs no spawn aleatório

[`WorldGenerator.cs:2322`](../../src/DiIiS-NA/D3-GameServer/GSSystem/GeneratorsSystem/WorldGenerator.cs#L2322):

```csharp
private static readonly List<int> Goblins = new()
{
    {5984},   // _treasuregoblin_a (Standard)
    {5985},   // _treasuregoblin_b (Odious Collector)
    {5987},   // _treasuregoblin_c (Gem Hoarder)
    {5988},   // (não está mapeado no enum ActorSno)
};
```

⚠️ Apenas **4 SNOs** spawnam no random. Os outros 7 variants (D, E, F, G, H, I,
J, K) **não aparecem aleatoriamente** — só via:
- Scripted events
- Quest spawns
- Specific encounters

Pra adicionar variants no spawn aleatório, é só adicionar SNO na list.
`PickRandom()` é uniforme — duplicar SNO aumenta o peso. Ex pra incluir Gem
Hoarder mais raro:

```csharp
private static readonly List<int> Goblins = new()
{
    5984, 5984, 5984,   // Standard 3x mais comum
    5985,                // Odious Collector
    5987,                // Gem Hoarder
    408989,              // _treasuregoblin_f (Gilded Baron)
    413289,              // _treasuregoblin_h (Insufferable)
};
```

## Como TESTAR

### Smoke test — basic spawn

1. Subir server, logar com player level 70
2. TP pra Cathedral L1 (vários LevelAreas elegíveis)
3. Andar por 5-10 floors
4. Esperado: ~3-5 goblins encontrados (vanilla, mult=1.0)

### Smoke test — 5x spawn

1. Editar `config.mods.json`: `"GoblinSpawn": { "Multiplier": 5.0 }`
2. `!game reload-mods` no chat
3. Andar pelos mesmos floors
4. Esperado: ~15-25 goblins (5× mais)

### Smoke test — Gelatinous Sire split

1. Force-spawn Gelatinous Sire Large via cheat (`!spawn 408354` ou similar)
2. Matar o Large
3. Esperado: 2-3 Mediums aparecem, players podem atacar
4. Matar todos Mediums → 4-9 Smalls aparecem
5. Matar todos Smalls → loot real dropa (rares + magic + gold + gems)

### Smoke test — drop scaling

1. Matar Blood Thief no Normal → ~3 stacks Blood Shards (~150 shards)
2. Matar Blood Thief no T16 → **~9 stacks** (~450 shards)
3. Diferença esperada: 2.9× pelo `DifficultyScalingFactor=0.1`

### Smoke test — GR block

1. Abrir um Greater Rift
2. Andar pelos floors do GR
3. Esperado: **ZERO goblins** spawnam (block hardcoded)
4. Sair pra Adventure Mode → goblins voltam a aparecer

## Como adicionar uma variant nova

```csharp
// Em SpecialMonsterDrops.cs:

// 1. Adicionar valor no enum
public enum GoblinDropProfile {
    ...
    MeuVariantNovo,
}

// 2. Adicionar mapping
private static readonly IReadOnlyDictionary<ActorSno, GoblinDropProfile> GoblinProfiles =
    new Dictionary<ActorSno, GoblinDropProfile> {
        ...
        [ActorSno._meu_goblin_novo] = GoblinDropProfile.MeuVariantNovo,
    };

// 3. Adicionar case no switch de TryGoblinVariantDrops
case GoblinDropProfile.MeuVariantNovo:
    SpawnN(target, viewer, 5, mult, () => target.World.SpawnGold(target, viewer));
    break;
```

E em `WorldGenerator.cs:2322` se quiser que apareça no spawn aleatório:
```csharp
private static readonly List<int> Goblins = new() {
    ...
    (int)ActorSno._meu_goblin_novo,
};
```

## Por que sem fidelidade 100%

- ✅ TC SNOs vêm do CASC (`.mon` files via offset 0x03ac)
- ✅ Drop profiles batem com a [Diablowiki](https://www.diablowiki.net/index.php?title=Treasure_Goblin)
- ✅ Difficulty scaling é proporcional ao expected do live D3
- ❌ Conteúdo das TCs continua sem `.trs` — implementamos hardcoded
- ⚠️ Mapping wiki-name→letter (B=Odious vs B=Insufferable) é educated-guess

Pra fidelidade 100% precisaria dos arquivos `.trs` originais (pre-2.4 D3).
Ver [`notes/chests/tecnico.md`](../chests/tecnico.md) pra investigação completa.

## Histórico

**Antes:**
- 1 gem extra hardcoded por goblin (sem variant differentiation)
- Sem split mecânico server-side (Gelatinous Sire não dividia)
- Sem minions pra Insufferable
- Sem scaling por difficulty
- Spawn rate fixo em 50% (não configurável)

**Agora:**
- Profile específico por variant baseado em wiki + TC SNOs reais
- Gelatinous Sire splita server-side (idempotente)
- Insufferable spawna minions no constructor
- Difficulty scaling via DifficultyScalingFactor
- Spawn rate configurável via GoblinSpawn.Multiplier (sem rebuild)
