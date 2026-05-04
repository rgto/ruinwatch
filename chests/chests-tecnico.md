# Drops dos baús — implementação técnica

Doc pro programador. Pra explicação simples pros players, ver
[`para-o-site.md`](para-o-site.md).

## Resumo executivo

- **Sistema legacy `LootManager` foi REMOVIDO dos baús** (2026-05-03).
  Agora 100% dos baús passam pelo path **Opção C** (fidelidade
  cosmética). LootManager continua existindo (monsters/barrels usam),
  mas chests não chamam mais.
- **Pool de items** é random global filtrado por type/level/class via
  `SpawnRandomEquip` — não restringido por TC porque os `.trs` sumiram
  do CASC moderno.
- **Distribuição de qualidade** (% magic / rare / legendary) bate com
  vanilla D3 por tipo de baú.
- **Special-case items** (Black Mushroom, Rainbow Chest, Leoric Crown,
  Leor Bone) drop direto via `World.SpawnItem(this, plr, gbid)`.
- **Greed** (Realm of Greed boss) **não é baú** — é Monster, drops
  seguem o pipeline normal de Monster (DataDrivenDropAdapter +
  DeathPayload).

## Pipeline atual (top-down)

```
Player abre baú
  ↓
LootContainer.OnTargeted()                 ← src/.../ActorSystem/Implementations/LootContainer.cs
  ↓
1. SPECIAL-CASE items (sempre dropam, GBID hardcoded)
     - Leor Bone (Highlands Manor firewood)
     - Black Mushroom (Adria's House)
     - Rainbow Chest (Map Vendor Cave Oasis)
     - Leoric's Crown (Royal Crypts urn)
  ↓
2. Companion drops (gold/craft/gem/potion) — GameModsConfig.Items.Loot.Chest
  ↓
3. Equip drops:
     a) TENTA: DataDrivenDropAdapter.TrySpawnLootFromActorTags()
          → Lê actor.TagMap[ActorKeys.LootTreasureClass]
          → TreasureClassResolver.Resolve(sno)
          → ⚠️ FALHA SEMPRE no momento (TC data ausente — ver §6)
     b) FALLBACK: SpawnEquipWithOfficialDistribution(plr)  ← Opção C
          → roll # items = BaseItems × ItemCountMultiplier × (1 + MF)
          → pra cada item, weighted-roll de tier (Magic/Rare/Leg)
          → SpawnRandomEquip(plr, plr, tier)
```

## Onde está o código

| Arquivo | Símbolo | Responsabilidade |
|---|---|---|
| [`LootContainer.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/LootContainer.cs) | `OnTargeted` | Entry point quando player abre baú |
| [`LootContainer.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/LootContainer.cs) | `SpawnEquipWithOfficialDistribution` | Path Opção C — dropa items com quality distribution |
| [`LootContainer.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/LootContainer.cs) | `RollChestQualityTier` | Weighted-roll Magic/Rare/Legendary |
| [`GameModsConfig.cs`](../../src/DiIiS-NA/D3-GameServer/GameModsConfig.cs) | `ChestEquipDrops`, `ChestQualityProfile` | Config classes |
| [`DataDrivenDropAdapter.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/DataDrivenDropAdapter.cs) | `TrySpawnLootFromActorTags` | TC-driven path (não funcional sem .trs) |
| [`TreasureClassResolver.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/DataDriven/Loot/TreasureClassResolver.cs) | `Resolve` | Resolver da árvore TC (vazia, MPQ não tem .trs) |
| [`World.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/World.cs) | `SpawnRandomEquip`, `SpawnItem` | Spawn efetivo dos items |
| [`Goblin.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Goblin.cs) | `Goblin` | Treasure Goblins comuns (Monster handler) |

## Config — `config.mods.json`

```json
"Items": {
  "Loot": {
    "ChestEquip": {
      "ItemCountMultiplier": 1.0,
      "ByQuality": {
        "0": { "BaseItems": 1.5, "MagicPct": 50.0, "RarePct": 30.0, "LegendaryPct": 20.0 },
        "1": { "BaseItems": 3.0, "MagicPct": 30.0, "RarePct": 40.0, "LegendaryPct": 30.0 },
        "2": { "BaseItems": 4.0, "MagicPct": 15.0, "RarePct": 35.0, "LegendaryPct": 50.0 }
      }
    }
  }
}
```

### Campos

- **`ItemCountMultiplier`** — multiplicador no número de items dropados. `1.0` = vanilla. `5.0` = 5x mais items por baú. Aplicado em cima do MF do player.
- **`ByQuality.<n>`** — perfil por `chest.Quality`:
  - `0` → baú normal (gizmo wood, cathedral standard, etc.)
  - `1` → baú "bloody" (Highlands Manor Bloody Chest, Zolt rare, etc.)
  - `2` → baú rare/resplendent/event (Rainbow Chest, Dakab Chest, X1 events)
- **`BaseItems`** — quantidade média de items que o baú dropa antes de aplicar multiplier e MF
- **`MagicPct` / `RarePct` / `LegendaryPct`** — peso relativo (não precisa somar 100, código normaliza). `LegendaryPct` inclui Set como subset natural.

### Reload em runtime

```
!game reload-mods
```

Sem precisar restart do server.

## Onde o `chest.Quality` é definido

[`LootContainer` constructor](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/LootContainer.cs#L29-L41):

```csharp
switch (sno)
{
    case ActorSno._trout_highlands_chest_bloody:
        Quality = 1;   // bloody
        break;
    case ActorSno._trout_fields_chest_rare:
    case ActorSno._a2dun_zolt_chest_rare:
    case ActorSno._x1_global_chest_startsclean:
        Quality = 2;   // rare / event
        break;
    // (default = 0 — baú normal)
}
```

Pra adicionar mais SNOs em quality=1 ou 2, é só estender esse switch.

## Special-case items (sempre dropam)

Items que **sempre** dropam quando aquele actor específico é aberto.
Definidos no `OnTargeted` via `World.SpawnItem(this, plr, gbid)`.

| Actor | GBID | Item dropado |
|---|---|---|
| `_trout_highlands_manor_firewood` | `-629520052` | Leor's Bone (Cain's quest item) |
| `_trout_newtristram_adria_blackmushroom` | `-1993550104` | Black Mushroom |
| `_caout_oasis_chest_rare_mapvendorcave` | `725082635` | Item da Rainbow Chest |
| `_a1dun_crypts_leoric_crown_holder` | `334197717` | **Leoric's Crown** (Unique_Helm_002_x1) |

> Os GBIDs são `StringHashHelper.HashItemName(internal_name)` — ver
> [parse_stringlist.py](../parse_stringlist.py) pra computar.

Esses special-cases NÃO substituem o drop normal — companion drops +
equip drops continuam acontecendo depois. Ex: ao abrir o urn da Crown,
o player ganha a coroa **+** ouro/gem/potion + items normais do baú.

## Greed e Treasure Goblin variants (não são baús — drops via DeathPayload)

Implementados em [`SpecialMonsterDrops.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/SpecialMonsterDrops.cs).
Hookado em `DeathPayload.cs` logo após o `DataDrivenDropAdapter.TrySpawnLoot`
— drops especiais ADICIONAM por cima dos normais (não substituem).

### Greed (Realm of Greed boss)

SNOs: `_p1_greed` (378665), `_p1_greed_ancient` (483082).

**Drops vanilla (multiplier=1.0):**
- 1× Boon of the Hoarder (Unique_Gem_014_x1, hash `-1045162197`) — guaranteed
- 4× legendaries forçados (`LootManager.Epic`)
- 10× pilhas de gold

Tudo escala linearmente com `Items.Loot.GreedDrops.Multiplier`. Ex
multiplier=2.0 → 2 Boons + 8 legs + 20 gold piles.

### Treasure Goblin variants

11 variants conhecidos no codebase (`_treasuregoblin_a` até `_treasuregoblin_k`).

**Drops baseados em [Diablowiki — Treasure Goblin](https://www.diablowiki.net/index.php?title=Treasure_Goblin)**, +
TC SNOs reais extraídos dos `.mon` files (DataBase/Base-full/Monster/) via offset 0x03ac:

| SNO | Variant (wiki name) | TC SNO oficial | Drop implementado |
|---|---|---|---|
| `_treasuregoblin_a` (5984) | **Standard Treasure Goblin** | 51067 | 1 gem extra |
| `_treasuregoblin_b` (5985) | **Odious Collector** | 129246 | 6 crafting reagents (no gold/gems) |
| `_treasuregoblin_c` (5987) | **Gem Hoarder** | 129262 | **22 gems stack** |
| `_treasuregoblin_d_splitter` (408354) | **Gelatinous Sire** (split) | 50997 | 1 gem (split é mecânica do client) |
| `_treasuregoblin_e` (408655) | **Rainbow Goblin** | 433906 | 1 gem (Whimsy portal em outro sistema) |
| `_treasuregoblin_f` (408989) | **Gilded Baron** | 50997 (genérica) | **15 pilhas de gold** (no items) |
| `_treasuregoblin_g` (391593) | **Malevolent Tormentor** | 95473 | 1 legendary + 2 rares + 3 gold |
| `_treasuregoblin_h` (413289) | **Insufferable Miscreant** | 414807 | 3 rares (minions em outra mecânica) |
| `_treasuregoblin_i` (428663) | **Blood Thief** | 428665 | **3 stacks de Blood Shards** (no gold/items) |
| `_treasuregoblin_j` (429161) | **Menagerist** | 429163 | (no-op — vanity pet system não existe) |
| `_treasuregoblin_k` (450993) | **Ascended** (post-wiki) | 451061 | 1 random legendary gem |

> ✅ **TC SNOs são reais** — extraídos de `.mon` files do CASC, mas as `.trs`
> targets ainda não estão no MPQ moderno (Loot 2.0 removeu).
> Pipeline `DataDrivenDropAdapter.TrySpawnLootFromActorTags` tenta ler primeiro;
> se vazio, cai no profile hardcoded acima.
>
> ⚠️ **Mapping wiki-name→letter (B=Odious vs B=Insufferable, etc.) é
> educated-guess** baseado em comportamento/sizes dos `.acr` files.
> Se algum variant estiver com profile errado, ajustar o dict
> `GoblinProfiles` em [`SpecialMonsterDrops.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ItemsSystem/SpecialMonsterDrops.cs).

### Como extrair TC SNO de qualquer monstro

`SNOTreasureClass*` ficam em offset **0x03ac** (= 28 header + 912) no `.mon` file:

```python
import struct
with open('TreasureGoblin_X.mon', 'rb') as f: data = f.read()
fk, main, rare, champ, ch_light = struct.unpack_from('<5i', data, 0x03ac)
# fk = SNOTreasureClassFirstKill
# main = SNOTreasureClass
# rare = SNOTreasureClassRare
# champ = SNOTreasureClassChampion
# ch_light = SNOTreasureClassChampionLight
```

(Confirmado contra [`Monster.cs:118-122`](../../src/DiIiS-NA/Core/MPQ/FileFormats/Monster.cs#L118-L122).)

### Como adicionar uma variant nova

```csharp
// Em SpecialMonsterDrops.cs:
private static readonly IReadOnlyDictionary<ActorSno, GoblinDropProfile> GoblinProfiles =
    new Dictionary<ActorSno, GoblinDropProfile>
    {
        ...
        [ActorSno._meu_goblin_novo] = GoblinDropProfile.GemsC, // ou criar nova profile
    };
```

Pra novo PROFILE:
1. Adicionar valor em `GoblinDropProfile` enum
2. Adicionar case em `TryGoblinVariantDrops` switch

### Existing implementation no DeathPayload (vai antes do special)

Ainda existe um drop legacy de gem em `DeathPayload.cs:1283-1284`:
```csharp
if (spawnedDynamic && Target is Goblin)
    Target.World.SpawnRandomGem(Target, lootSpawnPlayer);
```

Isso roda PRIMEIRO (qualquer goblin sempre dropa 1 gem random extra),
e DEPOIS o `SpecialMonsterDrops.TryGoblinVariantDrops` adiciona os
drops específicos do profile. Total = 1 gem genérica + N do profile.

Pra remover o legacy (deduplicar), tirar essas 2 linhas. Aí o
profile do `BasicA` (1 gem) cobre o caso default.

## Math — quantos items por baú?

```
items_dropados = round(BaseItems × ItemCountMultiplier × (1 + MagicFind))
```

Parte fracional vira chance de spawnar +1 item (averaging suave em vez
de truncar). Ex: total = 3.7 → spawna 3 garantido, 70% de chance de +1.
Média long-term = 3.7.

## Math — qual quality cada item tem?

Weighted-roll na distribuição configurada. Ex pra chest Q=0 (normal):
- 50% → Magic (tier 3-4)
- 30% → Rare (tier 5-7)
- 20% → Legendary (tier 8-10, inclui Set como subset)

Sem cap nem floor — distribuição é puramente proporcional aos weights.

## Magic Find

Aplicado APENAS na quantidade de items, não na qualidade — preserva
semântica do legacy (que aplicava MF como threshold-shift no rate-loop).

Em vanilla D3 real, MF afeta QUALIDADE (% chance de upgrade tier).
Implementar isso aqui seria fácil (multiplicar `LegendaryPct` por
`(1 + MF * fator)`) mas requer decisão de balance. Atual preserva
legacy.

## Por que não dá fidelidade 100%

### O que tem no CASC

Verificado em `src/DiIiS-NA/DataBase/Base-full/`:
- ✅ 19036 actors (`Actor/*.acr`) — chests referenciam `LootTreasureClass`
- ✅ ~25 `GameBalance/Items_*.gam`
- ✅ Stringlist completo
- ❌ Pasta `TreasureClass/` — **NÃO EXISTE**
- ❌ Arquivos `.trs` — **0 no projeto inteiro**

### Por que .trs sumiu

Blizzard removeu o sistema TreasureClass do client em **patch 2.4
(Loot 2.0)**, ~2014. Drop logic moderno é serverside. Players só
recebem o resultado, não o algoritmo.

### Tentativa de inverter Item→TC (falhou)

[`extract_treasureclass_inversion.py`](../tools/extract_treasureclass_inversion.py)
parseia `Items_*.gam` extraindo os 4 campos `SNOComponentTreasureClass*`
por item. Resultado: legendaries modernos têm os 4 campos = `-1`.

Verificado direto no binário do Unique_Helm_002 (Leoric's Crown):
```
SNOComponentTreasureClass        = -1
SNOComponentTreasureClassMagic   = -1
SNOComponentTreasureClassRare    = -1
SNOComponentTreasureClassLegend  = -1
```

Bate com Loot 2.0: legendaries não pertencem mais a TCs. São pickados
via Smart Loot quando uma TC dropa um Type+Quality compatível.

### Caminhos pra 100% (não implementados)

1. **Achar install antigo D3 (pre-2.4)** — Battle.net não distribui
   mais. Archives de comunidade (D3InfernalArchive, classicmodding)
   podem ter. Esforço: depende de achar.
2. **Reverse-engineering do server da Blizzard** — impossível.
3. **Crowdsource** — players logando drops por baú durante semanas.
   Esforço enorme, fidelidade média.

## Como TESTAR

### Smoke test do flow normal

1. `dotnet run --project src/DiIiS-NA/Blizzless.csproj`
2. Logar com player level 70
3. TP pra Cathedral Level 1 (lots of normal chests)
4. Abrir 10 baús
5. Esperado: ~15 items totais (10 × 1.5)
6. Distribuição: ~7 magic, ~4 rare, ~3 legendary

### Smoke test do Leoric Crown

1. Ir pro Royal Crypts (Defiled Crypts in Cemetery of the Forsaken,
   andar 2 ou 3)
2. Procurar o urn dourado com glow (`_a1dun_crypts_leoric_crown_holder`)
3. Abrir
4. Esperado: **sempre** dropa Leoric's Crown + companion drops + items
   normais

### Smoke test do "5x mode"

1. Editar `config.mods.json`: `"ItemCountMultiplier": 5.0`
2. `!game reload-mods` no chat
3. Abrir 10 baús normais
4. Esperado: ~75 items (5x mais)

### Sanity check de balance

Abrir 100 baús normais. Contar legendaries dropadas:
- Vanilla: esperado ~30 (100 × 1.5 × 0.20)
- Com MF=100%: esperado ~60 (× (1+1.0))

Desvio > 20% indica bug no roll.

## Roadmap

1. **Greed special case** quando user pedir (gold piles + Boon gem)
2. **Restringir pool por slot** (cathedral chest = só armor, weapon
   forge = só weapons) — médio esforço, alto cosmetic impact
3. **MF affecting quality** — mover MF do count pra distribuição
4. **Buscar dump CASC pre-2.4** — se aparecer, plug-and-play

## Histórico

**Antes (2026-05-03 e antes):**
- `LootManager.GetDropRates(quality, level)` retornava lista de
  probabilidades fixas por monsterQuality
- `LootManager.GetLootQuality` rolava tier baseado em difficulty +
  monster quality, com tabelas hardcoded enormes (~600 linhas)
- Distribuição era difícil de tunar, não batia com vanilla D3
- Crown chest dava items random (NÃO a coroa)

**Agora (Opção C, 2026-05-03):**
- Distribuição explícita por chest type, configurável em JSON
- ItemCountMultiplier configurável (1-5x sem rebuild)
- Defaults batem com vanilla D3
- Crown chest sempre dropa a Crown
- Path legacy LootManager removido dos baús (continua disponível pra
  monsters/barrels via DesctructibleLootContainer e DeathPayload)
