# Kadala — como funciona o RNG no nosso servidor

A Kadala (a NPC de Blood Shards em Hub) usa o **"mesmo" algoritmo do Diablo III oficial**, reproduzido fielmente no nosso servidor a partir do calculator do d3planner/maxroll. Cada item legendário tem peso individual.

## TL;DR

- Cada vez que você gasta shards num slot, **sempre** sai um item rare daquele tipo
- Esse rare tem uma chance de virar **legendary** (10% pra maioria, 5% pra amulet/ring)
- Se virar legendary, o jogo sorteia um item específico **com pesos**: itens comuns têm peso 100, raros têm 25 (4× mais difícil)
- O **Pattern seal** do Altar of Rites **dobra** a chance de virar legendary

## Custos por slot

| Slot | Custo (Blood Shards) | Chance de virar Legendary |
|---|---|---|
| Helm / Wizard Hat / Voodoo Mask / Spirit Stone | 25 | 10% |
| Shoulders | 25 | 10% |
| Chest Armor / Cloak | 25 | 10% |
| Gloves | 25 | 10% |
| Bracers | 25 | 10% |
| Belt / Mighty Belt | 25 | 10% |
| Pants | 25 | 10% |
| Boots | 25 | 10% |
| Shield / Crusader Shield | 25 | 10% |
| Source / Mojo / Quiver / Phylactery | 25 | 10% |
| **Amulet** | **50** | **5%** ⚠️ |
| **Ring** | **50** | **5%** ⚠️ |
| 1H Weapon | 75 | 10% |
| 2H Weapon | 75 | 10% |

> ⚠️ **Joia (amulet/ring) é metade da chance dos outros.** Não é bug, é assim no D3 oficial. É por isso que conseguir um Mara's Kaleidoscope é tão mais doloroso que um Witching Hour.

## "Por que esse item específico nunca cai?"

Quando o roll vira legendary, o jogo escolhe **qual** legendary entre todos os candidatos da sua classe pra aquele slot. Cada item tem um **peso**:

- **Peso 100** — item normal, todos têm chance igual entre si
- **Peso 75** — um pouco mais raro (Wand of Woh, Talisman of Akkhan, The Slanderer, Little Rogue)
- **Peso 50** — bem mais raro (Countess Julia's Cameo)
- **Peso 25** — chefão, **4× mais difícil que normal** (Mara's Kaleidoscope, Talisman of Aranoch, The Star of Azkaranth, Xephirian Amulet, Ancestors' Grace)

Esses pesos vêm direto da Blizzard — itens "raros" são raros de propósito porque são ou muito fortes ou facilmente craftáveis no Cube (Hellfire amulets, principalmente).

## Quanto demora pra dropar X?

### Wizard — Amuletos (custo 50 shards, 5% leg chance)

| Item | Peso | Média de shards pra dropar | Pra ter 80% de chance |
|---|---|---|---|
| The Flavor of Time | 100 | 16.500 | 26.515 |
| Squirt's Necklace | 100 | 16.500 | 26.515 |
| Eye of Etlich | 100 | 16.500 | 26.515 |
| Halcyon's Ascent | 100 | 16.500 | 26.515 |
| Tal Rasha's Allegiance | 100 | 16.500 | 26.515 |
| The Traveler's Pledge | 100 | 16.500 | 26.515 |
| Countess Julia's Cameo | 50 | 33.000 | 53.071 |
| **Mara's Kaleidoscope** | **25** | **66.000** | **106.183** |
| Talisman of Aranoch | 25 | 66.000 | 106.183 |
| The Star of Azkaranth | 25 | 66.000 | 106.183 |
| Xephirian Amulet | 25 | 66.000 | 106.183 |

### Wizard — Botas (custo 25 shards, 10% leg chance)

| Item | Média | 80% de chance |
|---|---|---|
| Fire Walkers | 2.250 | 3.601 |
| Nilfur's Boast | 2.250 | 3.601 |
| Ice Climbers | 2.250 | 3.601 |
| Firebird's Tarsi | 2.250 | 3.601 |
| (todas as 9 botas wizard com peso 100) | 2.250 | 3.601 |

### Wizard — Wands (custo 75 shards, 10% leg chance)

| Item | Peso | Média | 80% de chance |
|---|---|---|---|
| Aether Walker | 100 | 32.063 | 51.542 |
| Chantodo's Will | 100 | 32.063 | 51.542 |
| Slorak's Madness | 100 | 32.063 | 51.542 |
| (e os outros wands peso 100) | 100 | 32.063 | 51.542 |
| **Wand of Woh** | **75** | **42.750** | **68.749** |

> Esses números assumem **sem Pattern altar**. Com Pattern, divida tudo por 2.

## Pro Tips 💡

### 1. **Faça o Altar of Rites — Pattern seal primeiro**
O seal **Pattern** dobra a chance de ANY Kadala drop virar legendary. É o seal mais valioso pra farmar shards. Sem Pattern você precisa do dobro de shards na média.

### 2. **Não gambie nos slots errados**
- Wizard NÃO pode comprar Mojo/Quiver/Voodoo Mask — o servidor agora bloqueia esses cliques antes de cobrar shards. Mas em outros private servers vc perdia tudo. Aqui você não perde nada se tentar.
- Cada classe tem seus próprios offhand: Wizard usa **Source**, WD usa **Mojo**, DH usa **Quiver**, Necro usa **Phylactery**, qualquer um pode usar **Shield**.

### 3. **Smart Loot ainda funciona**
Se você é Wizard e dropar um Wand of Woh, ele vai vir com **stats focados em Intelligence** (não Strength). Smart Loot afeta os affixes do item — não a chance de drop em si.

### 4. **1H vs 2H weapons são pools separados**
Quando você clica em "1H Weapon", você só pode dropar items 1-mão (wand, sword, axe, dagger, mace, etc.). Mesma coisa pra 2H. Eles não competem entre si — então um wizard que quer Wand of Woh deve gambar 1H, não 2H.

### 5. **Tier <16 não desbloqueia mais cedo**
A Kadala só fica disponível a partir do level 16. Items que oficialmente desbloqueiam antes (Squirt's no level 11, Goldwrap no level 11, etc.) só viram acessíveis quando você bate level 16 também.

## "Mas e se eu quiser ver as chances pra MINHA classe?"

Manda no Discord — temos as planilhas completas das 7 classes (~1.500 itens no total) com peso, chance, custo médio e todos os detalhes.

## Histórico

**Atualmente (sistema d3planner-fiel):**
- 10% / 5% legendary (depende do slot)
- Itens com peso individual — chefões são raros de verdade
- Pattern altar dobra a chance corretamente
- Validação contra fonte oficial pública

---

*Se quiser ver os números crus / formulas / source code, tudo está em `notes/kadala-by-d3planner/` no nosso GitHub.*
