# Drops dos Baús e Inimigos Especiais

Como funciona o RNG de loot dos baús, da Greed e dos Treasure Goblins
no nosso servidor.

## TL;DR

- Baús dropam items com **distribuição vanilla D3**: normal = mais coisa
  azul, raro = mais legendaries
- **Coroa do Leoric** sempre dropa no urn dela no Royal Crypts
- **Greed** (boss do Realm of Greed) sempre dropa **Boon of the Hoarder**
- Cada **Treasure Goblin** tem seu próprio loot — Gem Hoarder dá gemas,
  Odious Collector dá legendary, etc.
- **Magic Find** aumenta a quantidade de items dropados

## Baús — quanto dropa de cada tipo

| Tipo de baú | Items por baú (média) | Magic | Rare | Legendary/Set |
|---|---|---|---|---|
| **Normal** (madeira simples no chão) | ~1.5 | 50% | 30% | 20% |
| **Especial** (Bloody Chest do Highlands Manor, etc.) | ~3 | 30% | 40% | 30% |
| **Raro** (Rainbow Chest, Dakab Chest, X1 events) | ~4 | 15% | 35% | **50%** |

> "Items por baú (média)" é antes de Magic Find. Com 100% MF, os números dobram.

## Exemplos

### Cenário 1: farming Cathedral Level 1 (baús normais)

Você abre 10 baús normais com MF=0%:
- Items totais: **~15** (10 × 1.5)
- ~7-8 magic (azul)
- ~4-5 rare (amarelo)
- ~3 legendary (laranja)

### Cenário 2: Rainbow Chest (raro) com MF=100%

Você abre 1 Rainbow Chest com MF=100%:
- Items totais: **~8** (4 × 2)
- ~1 magic
- ~3 rare
- ~4 legendary

> **Dica:** Baús raros dropam quase 4× mais legendaries por abertura
> que os normais. Foca neles se quer maximizar leg-per-time.

## Baús e items especiais

### Crown do Leoric (sempre dropa)

No **Royal Crypts** (descendo do Cemetery of the Forsaken), tem um urn
dourado com glow chamado "Leoric's Crown Holder". Quando você abre,
**sempre** dropa a **Leoric's Crown** legendary helm — pra **cada
player na pickup range** (party fica todo mundo bem servido).

Além da coroa, o urn também dropa companion drops normais (gold/gem/
potion) + items normais do baú.

### Black Mushroom (Adria's House)

No basement da Adria, tem um Black Mushroom que sempre dropa. É item
de quest (Cain's recipe pra Staff of Herding).

### Rainbow Chest (Map Vendor Cave)

Caverna escondida no Oasis (Act 2). Sempre dropa 1 item específico do
event Rainbow.

## Greed (Realm of Greed boss)

Quando você mata a **Greed** (Demon do Realm of Greed, boss do portal
amarelo do Goblin), ela dropa drops específicos:

| Item | Quantidade |
|---|---|
| **Boon of the Hoarder** (legendary gem) | 1× |
| Legendaries forçados | 4× |
| Pilhas massivas de gold | 10× |

Tudo isso **garantido**. É o jackpot do farm de gold em Torments altos —
a Boon of the Hoarder também é um dos melhores legendary gems pra
gold-find builds.

## Treasure Goblins — cada variant dropa coisa diferente

São **11 variants** de Treasure Goblins, cada um com loot table própria
baseada na descrição oficial da Diablowiki.

| Variant | Como reconhecer | O que dropa |
|---|---|---|
| **Standard Treasure Goblin** | Verde-marrom comum | Items + ouro + gem extra |
| **Odious Collector** | Verde brilhante | **Pilhas de crafting materials** (sem ouro nem gemas) |
| **Gem Hoarder** | Pele de diamante (brilho azul/branco) | **Stack enorme de 20-25 gemas** |
| **Gelatinous Sire** | Roxo/gelatinoso | **Splita em 2-3 mini-goblins** (que splitam de novo, total 7-9) — cada um dropa como standard |
| **Rainbow Goblin** | Arco-íris colorido | Loot normal **+ portal pra Whimsydale** |
| **Gilded Baron** | Dourado brilhante | **APENAS ouro — pilhas e mais pilhas** |
| **Malevolent Tormentor** | Marrom escuro tinted | Items melhores + **legendary quase garantido** + ouro |
| **Insufferable Miscreant** | Comum + **mini-goblins minions** | Items de qualidade superior (mais rares) |
| **Blood Thief** | Roxo escuro | **Stacks de Blood Shards** (sem ouro nem items!) |
| **Menagerist** | Gaiola nas costas | **Vanity pet** (cosmético — em breve) |
| **Ascended** | Variant nova | 1 legendary gem random |

> **Importante:** os drops listados são **ESPECÍFICOS** por variant — ADICIONAIS
> aos drops normais que qualquer goblin já tem (1 gem random + gold).
> Um Gem Hoarder, por exemplo, dropa **23 gemas no total** (22 do profile + 1 da base).

### Comparação rápida — qual variant procurar?

- **Quer items?** Caça **Malevolent Tormentor** ou **Insufferable Miscreant**
- **Quer gold?** Caça **Gilded Baron** (15+ pilhas garantidas)
- **Quer Blood Shards pra Kadala?** Caça **Blood Thief** (3 stacks)
- **Quer gemas pra socketar?** Caça **Gem Hoarder** (22 de uma vez!)
- **Quer crafting materials?** Caça **Odious Collector**
- **Quer level up Whimsy?** Caça **Rainbow Goblin** (raríssimo)
- **Quer Boon of the Hoarder?** Caça **Greed** no Realm of Greed

### Onde aparecem

- Goblin variants podem aparecer em **Adventure Mode** (Bounties, Nephalem Rifts)
- **Rainbow Goblin** pode aparecer **também em Campaign Mode**
- **Greater Rifts NÃO têm goblins** (regra vanilla D3)
- Em Nephalem Rifts às vezes aparecem **packs de 6-12 goblins** de uma vez
- Em hardcore mode, em vez de goblin, aparece **uma vaca** (easter egg D2)

## Magic Find ajuda?

Sim — **MF aumenta a quantidade** de items dropados nos baús (e amplia
o número de drops esperado em geral).

- MF 50% → 1.5× items por baú
- MF 100% → 2× items por baú
- MF 200% → 3× items por baú

A **distribuição** (% magic/rare/legendary) não muda com MF — só a
quantidade aumenta.

## "Por que o item X específico nunca cai do baú?"

Os baús dropam de um pool **random uniforme** dentro de cada tier
(legendary, rare, magic) filtrado pela sua classe e nível. Então
todos legendaries do tipo "Boots" pra Wizard têm chance igual de cair
quando o roll legendary acontece em boots.

Diferente da **Kadala** (onde itens individuais têm peso específico —
Mara's Kaleidoscope é 4× mais difícil que Witching Hour), nos baús
TODOS os legendaries do mesmo slot têm chance igual.

> **Por quê:** A Blizzard removeu a configuração detalhada de drop por
> baú em 2014 (patch Loot 2.0). Sem esses dados, não temos como saber
> quais itens específicos cada baú deveria preferir. **A Kadala é
> exceção** porque conseguimos reverse-engineer dos calculators do
> d3planner — chest drops não têm fonte equivalente.

## Histórico

**Antes (sistema legacy):**
- Probabilidades hardcoded difíceis de tunar
- Crown chest dava items random (NÃO a coroa)
- Greed e Goblins variants tinham drops genéricos sem diferenciação
- Sem multipliers configuráveis

**Agora:**
- Distribuição vanilla-like por tipo de baú (50/30/20 normal, etc.)
- Crown chest sempre dropa a coroa
- Greed sempre dropa Boon of the Hoarder + 4 legs + 10 gold piles
- Cada Goblin variant tem drop diferenciado (gemas, legendaries, mats)
- Magic Find continua funcionando

---

*Detalhes técnicos, fórmulas, source code: `notes/chests/tecnico.md`
no nosso GitHub.*
