# Kadala — algoritmo reconstruído

Este doc explica como o RNG da Kadala funciona, baseado em engenharia
reversa do d3planner (ver `gen_kadala_csv.py`) e validado contra o
calculator público em `https://maxroll.gg/d3/d3-gamble-calculator`
(17/17 spot-checks bateram exato no Wizard, 2026-05-03).

O objetivo é ter referência pronta pra portar a lógica pra C# em
[`Kadala.cs`](../../src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Kadala.cs).

---

## 1. Fontes de dados

### `https://assets-ng.maxroll.gg/d3planner/data.json` (1.28 MB, JSON público)

Três tabelas relevantes:

| Tabela | Tamanho | Conteúdo |
|---|---|---|
| `dropData` | 715 entries | Pool de drop da Kadala. Cada entry: `{level, weight, <classFlags>, hardcore?}`. Chaveado por `id` interno. |
| `items` | 1107 entries | Catálogo completo de itens. Cada entry: `{id, name, type, quality, ...}`. |
| `itemTypes` | 72 entries | Definição dos tipos de item. Cada entry: `{slot, name, class?, classes?, ethereal?, ...}`. |

**Como conectar:** `dropData[id]` ⨝ `items[id]` (713/715 ids batem — os 2
restantes são consumables tipo `Consumable_Sanctify_Legendary_Item` que
não dropam de Kadala).

### Fonte do código React do d3planner

[`d07RiV/d3planner` no GitHub](https://github.com/d07RiV/d3planner),
arquivo `game-new/src/views/kadala/index.js`. Esse arquivo tem a fórmula
original que reproduzi e validei.

---

## 2. Filtros de eligibility

Pra montar a pool de drops da classe X no nível L:

### Filtros sobre `itemType` (descarta o tipo inteiro)
- `itemType.class` definida e `!= X` → skip
- `itemType.classes` definida e `X` não está na lista → skip
- `itemType.ethereal == True` → skip (ethereals do patch 2.7+ não dropam
  de Kadala, são drops específicos de bosses)
- `itemType.slot == "follower"` → skip (templar relics, scoundrel tokens
  e enchantress focus não vendem em Kadala)

### Filtros sobre `dropData[id]` (descarta o item específico)
- `dropData[id].hardcore == True` e player não é HC → skip
  (ex.: Ancestors' Grace é HC-only)
- Item tem flag de classe X (`dropData[id][X] == True`) → **include**
- Item NÃO tem nenhuma flag de classe → **include** (class-agnostic, todo
  mundo pode comprar)
- Item tem flag de outra classe sem ter a sua → skip
- `dropData[id].level > max(playerLevel, 16)` → skip
  (Kadala desbloqueia em level 16, items com `level < 16` ficam disponíveis
  desde o desbloqueio)

### Pegadinhas notadas
- Items class-agnostic NÃO têm flags de classe nenhuma. Items que
  qualquer classe pode usar (tipo "Hack" 1H axe) têm flags de **TODAS**
  as classes elegíveis (barb, crusader, monk, necro, witchdoctor,
  wizard) marcadas como true.
- `wand`, `mojo`, `source`, `voodoomask`, `spiritstone`, `wizardhat`,
  `quiver`, `cloak`, `mightyweapon`, `mightybelt`, `flail`, `ceremonialknife`,
  `daibo`, `phylactery`, `crusadershield`, `scythe`, `handcrossbow` etc.
  têm `itemType.class` único — só uma classe usa.
- `spear`, `axe`, `mace`, `sword`, `dagger` (1H), `bow`, `crossbow`,
  `axe2h`, `mace2h`, `sword2h`, `staff`, `polearm`, `shield` têm
  `itemType.classes` (lista). Multi-classe.

---

## 3. O modelo de buckets

Quando você gasta shards na Kadala, você clica num slot específico
(Helm, Chest, Weapons, Off-Hand, etc.). Cada slot é um **bucket** com:
- Um custo fixo em shards por aposta
- Uma chance de upgrade rare→legendary
- Uma soma de pesos de todos os legendaries elegíveis (filtrados pela classe)

### Mapa itemType → bucket (validado)

| Bucket | itemTypes | Cost (shards) | Leg upgrade chance |
|---|---|---|---|
| `head` | helm, wizardhat, voodoomask, spiritstone | 25 | 10% |
| `shoulders` | shoulders | 25 | 10% |
| `chest` | chestarmor, cloak | 25 | 10% |
| `belt` | belt, mightybelt | 25 | 10% |
| `pants` | pants | 25 | 10% |
| `boots` | boots | 25 | 10% |
| `bracers` | bracers | 25 | 10% |
| `gloves` | gloves | 25 | 10% |
| `amulet` | amulet | 50 | **5%** |
| `ring` | ring | 50 | **5%** |
| `1h` | wand, dagger, sword, mace, axe, spear, fistweapon, flail, mightyweapon, ceremonialknife, scythe, handcrossbow | 75 | 10% |
| `2h` | sword2h, axe2h, mace2h, staff, polearm, daibo, flail2h, mightyweapon2h, scythe2h, bow, crossbow | 75 | 10% |
| `offhand` | source, mojo, quiver, shield, crusadershield, phylactery | 25 | 10% |

### Os dois detalhes não-óbvios

**(1) Jewelry (amulet, ring) tem upgrade 5%, não 10%.** Isso explica por
que amuletos parecem 2x mais raros do que se esperava. É assimetria real
do D3 ao vivo — não bug do calculator.

**(2) Weapons 1H e 2H são buckets SEPARADOS no d3planner.** Quando você
clica em "Weapons" na UI da Kadala in-game, o jogo internamente decide
1H vs 2H (provavelmente 50/50, mas o d3planner mostra só a probabilidade
condicional dentro de cada bucket). Pra fidelidade exata ao live, é
preciso confirmar com data-mining se realmente é 50/50 ou outra split.

---

## 4. Os pesos (`weight`) no `dropData`

Os pesos são um número int por item. Valores observados:

| Weight | Significado | Exemplos |
|---|---|---|
| 100 | Comum (default) | maioria dos legendaries |
| 75 | Levemente mais raro | Wand of Woh, The Slanderer, Little Rogue, Talisman of Akkhan |
| 50 | Mais raro | Countess Julia's Cameo |
| 25 | Bem mais raro (4x) | Mara's Kaleidoscope, Talisman of Aranoch, The Star of Azkaranth, Xephirian Amulet, Ancestors' Grace |

Os 25-weight em amuletos são os "Hellfire amulet outcomes" — itens que o
D3 aplica peso menor pra balancear porque também são craftáveis no cube
ou drop garantido em outras fontes.

> **Esses são os "pesos hardcoded" referenciados no doc legado** —
> não confundir com `10/40/50` que era quality-weight (legendary/rare/magic).

---

## 5. As fórmulas

### Notação
- `cost` = shards por aposta no bucket (ver tabela §3)
- `legChance` = chance de upgrade rare → legendary no bucket (10% ou 5%)
- `weight` = peso do item específico no `dropData`
- `bucketTotal` = soma dos pesos de TODOS os items elegíveis no mesmo bucket
- `typeTotal` = soma dos pesos de TODOS os items elegíveis no mesmo `itemType`

### Probabilidade de dropar o item específico em UMA aposta na Kadala

```
chance_dentro_do_bucket  = weight / bucketTotal
chance_de_legendary      = legChance
chance_por_aposta        = legChance * weight / bucketTotal
```

### Shards médios pra dropar o item

```
avg_shards = cost / chance_por_aposta
           = cost * bucketTotal / (legChance * weight)
```

> Equivalente à fórmula do React (`cost * 10 / chance` pra buckets com
> 10% upgrade), mas escrita de forma genérica pra cobrir o 5% de jewelry.

### Shards pra ter ≥ p% de chance de pelo menos 1 drop

Modelo: cada aposta é uma Bernoulli independente com probabilidade
`q = chance_por_aposta` de sucesso. Probabilidade de N falhas seguidas =
`(1-q)^N`. Queremos `1 - (1-q)^N ≥ p` →

```
N = ln(1 - p) / ln(1 - q)
shards_para_p_pct = cost * N
                  = cost * ln(1 - p) / ln(1 - q)
```

(Atenção: `p` em decimal, ex.: `0.80` pra 80%.)

### Death's Breaths médios pra cubear o item via upgrade-rare

Esse é um caminho alternativo (não usa Kadala): você pega um rare do
`itemType` certo e usa o "Upgrade Rare" do Kanai's Cube (custa 25 DB +
50 caches de outros materiais). O resultado é um legendary aleatório do
mesmo `itemType` (pool diferente da Kadala — é o weight DENTRO do tipo,
não dentro do bucket).

```
chance_no_upgrade = weight / typeTotal
avg_breaths       = 25 / chance_no_upgrade
```

### Exemplos validados (Wizard)

| Item | Type | Bucket | Weight | BucketTotal | Avg Shards | Conferido com d3planner |
|---|---|---|---|---|---|---|
| The Flavor of Time | amulet | amulet | 100 | 1650 | `50 / (0.05 * 100/1650)` = **16500** | OK 16500 |
| Mara's Kaleidoscope | amulet | amulet | 25 | 1650 | `50 / (0.05 * 25/1650)` = **66000** | OK 66000 |
| Aether Walker | wand | 1h | 100 | 4275 | `75 / (0.10 * 100/4275)` = **32062** | OK 32063 |
| Wand of Woh | wand | 1h | 75 | 4275 | `75 / (0.10 * 75/4275)` = **42750** | OK 42750 |
| Schaefer's Hammer | mace2h | 2h | 100 | 2600 | `75 / (0.10 * 100/2600)` = **19500** | OK 19500 |
| Fire Walkers | boots | boots | 100 | 900 | `25 / (0.10 * 100/900)` = **2250** | OK 2250 |

---

## 6. Como portar pra C#

### Estrutura de dados sugerida

```csharp
public sealed record KadalaItem(
    int Gbid,            // resolve do nome via game data
    string ItemTypeKey,  // ex.: "wand", "wizardhat"
    string Bucket,       // ex.: "1h", "amulet"
    int Weight,
    int Level);

public sealed record KadalaBucket(
    string Key,
    int ShardCost,
    double LegendaryUpgradeChance);

// pool por (classe, bucket) — pré-computado no startup
public sealed class KadalaPool
{
    public IReadOnlyList<KadalaItem> Items { get; init; }
    public int TotalWeight { get; init; }
    public KadalaBucket Bucket { get; init; }
}
```

### Constantes

Hardcode os 13 buckets como `static readonly`:

```csharp
private static readonly KadalaBucket Head    = new("head",    25, 0.10);
private static readonly KadalaBucket Amulet  = new("amulet",  50, 0.05);
private static readonly KadalaBucket Ring    = new("ring",    50, 0.05);
private static readonly KadalaBucket OneHand = new("1h",      75, 0.10);
private static readonly KadalaBucket TwoHand = new("2h",      75, 0.10);
private static readonly KadalaBucket OffHand = new("offhand", 25, 0.10);
// ... resto idêntico aos da §3
```

E o map `itemType → bucket` como `Dictionary<string, KadalaBucket>`.

### Loop de carregamento (startup)

1. Ler `<class>.csv` pra cada uma das 7 classes (gerados por
   `gen_kadala_csv.py`).
2. Pra cada linha, resolver o `Gbid` do item via lookup no game data
   (vai precisar mapear `item_name` → `Gbid` ou ter o `id` do d3planner
   no CSV — sugestão: adicionar coluna `d3planner_id` no CSV se for
   necessário).
3. Agrupar por `(charClass, bucket)` num `Dictionary<(int, string), KadalaPool>`.

### Roll na hora da compra

```csharp
public int RollLegendary(ToonClass charClass, string bucketKey, IRng rng)
{
    var pool = _pools[(charClass, bucketKey)];
    int roll = rng.Next(pool.TotalWeight);
    int cum = 0;
    foreach (var item in pool.Items)
    {
        cum += item.Weight;
        if (roll < cum) return item.Gbid;
    }
    throw new InvalidOperationException("weighted roll fell off the table");
}

public int? GambleOnce(ToonClass charClass, string bucketKey, IRng rng)
{
    var pool = _pools[(charClass, bucketKey)];
    // 1) Cobrar shards (caller faz: bloodshards -= pool.Bucket.ShardCost)
    // 2) Sempre dropa um item rare (gerar via flow normal de rare drop)
    // 3) Com chance leg_upgrade_chance, upgrade pra legendary específico
    if (rng.NextDouble() < pool.Bucket.LegendaryUpgradeChance)
        return RollLegendary(charClass, bucketKey, rng);
    return null;  // ficou rare
}
```

### Mapping `bucketKey` ↔ slot na UI da Kadala

A UI in-game tem 12 slots clicáveis (não 13). O bucket `1h` e `2h` ficam
no MESMO slot "Weapons". Isso significa que ao clicar em "Weapons", o
servidor precisa primeiro decidir qual bucket usar:

- **Opção A** — split fixo (provavelmente 50/50; não confirmado): rolar
  `rng.Next(2)` pra escolher 1H ou 2H, depois usar o bucket escolhido.
- **Opção B** — pool unificado: tratar 1H+2H como um bucket único só.
  Os números do d3planner não batem com isso, mas pode ser que o
  d3planner esteja modelando errado. Vale validar empiricamente
  observando dropos no live (ou data-mine real).

**Decisão recomendada:** começar com Opção A (50/50) porque é o que
reproduz o d3planner. Se descobrir depois que o real é diferente, é
trivial trocar.

---

## 7. O que NÃO está validado / pendente

1. **Split 1H/2H em "Weapons"** — d3planner separa, mas não confirmei se
   o engine real faz 50/50 ou outra proporção. Faltou data-mine direto
   do binário do D3 (a tentativa anterior via Ghidra não conseguiu
   localizar a função do roll — ver `project_kadala_treasureclass.md`).

2. **Mapping nome → Gbid** — o CSV tem `item_name`, mas pra usar no
   servidor precisamos do `Gbid` (hash do `id` interno do D3). Tem duas
   opções:
   - Buscar pelo nome em `GameBalance/Items_*.gam` (precisa ter os items
     no DataBase).
   - Adicionar coluna `d3planner_id` no CSV (que é o `id` no `dropData`,
     ex.: `Unique_Amulet_104_x1` pra Mara's Kaleidoscope) e cruzar com
     os GameBalance items pelo `id`. Mais robusto que matchar por nome.

3. **Outros parâmetros que podem afetar o roll real:**
   - **Buff de Kanai's Cube "Sanctify"** → garante legendary no próximo
     gamble (ignora o `legChance`). Não modelado.
   - **Altar of Rites — Pattern seal** já está implementado no servidor:
     re-roll se primeiro roll não foi legendary, dobrando chance líquida
     pra ~20% (helm/chest/weapons) ou ~10% (jewelry).
   - **Smart loot** afeta affixes do legendary, não a chance de drop.
     Não relevante pra esse algoritmo.

4. **CSVs gerados refletem o snapshot atual do `data.json`** — se o
   d3planner atualizar (novos items, balance changes), regenerar com
   `python gen_kadala_csv.py --refresh`.

---

## 8. Validação recomendada antes de promover pra produção

1. **Unit tests** da fórmula com os 17 casos do Wizard que estão em
   `gen_kadala_csv.py:SPOT_CHECKS_WIZARD`. Se o C# não reproduzir
   exato, tem bug na implementação.
2. **Simulação Monte Carlo** — rodar 1M de rolls e comparar a
   distribuição empírica vs `avg_shards` do CSV. Tolerância ±2%.
3. **Diff vs comportamento atual** — exportar logs de drops antes/depois
   numa staging pra ver se algum item virou inacessível.

## Ver também

- [`gen_kadala_csv.py`](gen_kadala_csv.py) — extrator + fórmulas em código
- [`kadala-extraction.md`](kadala-extraction.md) — log da investigação
  Ghidra que precedeu essa descoberta
- `~/.claude/projects/.../memory/project_kadala_treasureclass.md` —
  contexto completo do trabalho anterior em TreasureClass
