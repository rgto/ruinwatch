# Drop rate de Legendary, Ancient e Primal — guia pros players

Como funcionam os drops de items lendários (laranja), Ancient (laranja
com fundo dourado) e Primal Ancient (vermelho) no nosso servidor —
**Diablo III Season 28** vanilla.

## TL;DR

- **Ancient** = chance flat de **10%** pra TODO legendary, em qualquer dificuldade
- **Primal** = chance flat de **0.25%** (1 em 400) pra TODO legendary
- **Primal só dropa depois de você completar GR70 solo** (account-wide)
- A dificuldade NÃO altera essas chances individuais — ela aumenta o
  **VOLUME** de legendaries que você vê (T16 = 90× mais legs que Normal)
- **Cube Nilfur** (Convert Set Item) NUNCA produz Ancient/Primal — vanilla
- **Primal NÃO tem stats 50% maiores** — compartilha o mesmo cap de Ancient,
  só que com **TODOS os affixes no MAX**

## Como funciona o roll de qualidade

Pra cada legendary que dropa, o jogo faz **1 roll uniforme [0..1]** e testa:

```
roll <= 0.0025  AND tem GR70 unlock  →  Primal Ancient (vermelho)
roll <= 0.10                          →  Ancient (laranja-dourado)
caso contrário                        →  Normal Legendary (laranja)
```

Resultado por difficulty:

| Difficulty | Ancient | Primal* | Normal Legendary |
|---|---|---|---|
| Qualquer (Normal..T16) | 9.75% | 0.25%\*\* | ~90% |

> \* Primal requer GR70 unlock (account-wide). Se ainda não tem, vira Ancient.
> \*\* Estes valores são FIXOS — não mudam com a dificuldade.

## O que cada rank faz

| Rank | Cor da aura | Stats primários | Affixes secundários |
|---|---|---|---|
| **Normal Legendary** | Laranja | base do item | Random rolls (mín-máx) |
| **Ancient** | Laranja + dourado | **×1.30** (30% maior) | Random rolls (mín-máx) |
| **Primal Ancient** | **Vermelho** | **×1.30** (mesmo cap de Ancient) | **TODOS os affixes no MAX** |

> ⚠️ **Atenção:** Primal NÃO tem stats 50% maiores que Ancient. Compartilha
> o mesmo cap. A diferença é que Primal força os affixes secundários ao
> valor máximo absoluto.

### O que escala vs o que não escala

✅ **Escala com Ancient/Primal:**
- Weapon Damage Min/Max (DPS sobe)
- Armor (defense sobe)

❌ **NÃO escala:**
- Attacks per Second (velocidade do ataque continua igual)
- Affixes secundários (Crit Chance, Cooldown Reduction, etc.) — só
  Primal força ao max nesses

## Tabela de difficulty — quanto loot escala

A dificuldade NÃO muda a chance de Ancient/Primal por leg. O que muda
é o **volume** de loot dropado E o **gold find**:

| Dificuldade | Bônus de Gold | Multiplicador de Drop Lendário |
|---|---|---|
| Normal | 0% | 1.00× |
| Hard | +75% | 1.15× |
| Expert | +150% | 1.33× |
| Master | +200% | 1.75× |
| **T1** | **+300%** | **2.00×** (base inicial de endgame) |
| T2 | +400% | 2.50× |
| T3 | +550% | 3.50× |
| T4 | +800% | 4.80× |
| T5 | +1150% | 7.00× |
| **T6** | **+1600%** | **10.00×** |
| T7 | +1850% | 12.00× |
| T8 | +2150% | 15.00× |
| T9 | +2500% | 20.00× |
| **T10** | **+3000%** | **26.00×** |
| T11 | +3500% | 33.00× |
| T12 | +4100% | 41.00× |
| T13 | +4800% | 52.00× |
| T14 | +5400% | 63.00× |
| T15 | +6100% | 75.00× |
| **T16** | **+7000%** | **90.00×** (volume massivo de lendários no chão) |

> Os multipliers dizem "quantas vezes mais legs comparado ao Normal".
> T16 dropa **90× mais legendaries por hora** que Normal — mas a
> proporção Ancient/Primal por leg dropado é a mesma.

## Onde dropam

Todos os drops legendários passam pelo mesmo roll de Ancient/Primal:

| Fonte | Pode dropar Ancient? | Pode dropar Primal? |
|---|---|---|
| Monstros normais | ✅ | ✅ (precisa GR70 unlock) |
| Champion / Rare / Boss kills | ✅ | ✅ |
| **Greed** (Realm of Greed) | ✅ | ✅ |
| Treasure Goblins (Malevolent, etc.) | ✅ | ✅ |
| **Baús** (chests) | ✅ | ✅ |
| **Kadala** (Blood Shards) | ✅ | ✅ (não duplica com Altar Warning) |
| **Kanai's Cube — Reforge Legendary** | ✅ | ✅ |
| **Kanai's Cube — Convert Set Item (Nilfur)** | ❌ | ❌ |

> ⚠️ **Cube Nilfur** (Convert Set Item) NUNCA dropa Ancient/Primal.
> É hardcoded vanilla D3 — sempre vira Legendary normal.

## Mecânica especial — Altar of Rites

Se você tiver desbloqueado o nodo **Warning** do Altar of Rites
(Season 28), todo Primal que dropar no chão (drop físico, não Kadala
nem Cube) **automaticamente dropa um segundo Primal extra** ao lado.

Aplica APENAS pra:
- ✅ Drops de monstro / chest / Greed / Goblin
- ❌ Items comprados na Kadala
- ❌ Items do Kanai's Cube

## Exemplos práticos

### Cenário: 100 legendaries em qualquer torment

- ~89-90 Normal Legendary
- ~10 Ancient
- ~0.25 Primal (= 1 em 400)

Mesma proporção em **Normal e em T16**! A diferença é o **tempo** pra
chegar a 100 legendaries:
- Em **Normal**, demora muito (1× volume base)
- Em **T16**, demora pouco (90× volume)

### Cenário: farmar Primals

1. Tem que **completar GR70 solo** uma vez (account-wide unlock).
   "Solo" = grupo de 1 player. Vale qualquer classe da conta.
2. **HC e SC têm unlocks separados** (vanilla S28). Limpar GR70 no SC
   não destrava no HC e vice-versa.
3. Depois é só farmar legendaries — qualquer fonte funciona (mob,
   chest, Goblin, Greed, Kadala)
4. A cada **400 legendaries dropados**, 1 será Primal (média)
5. **T16 acelera o farm** porque dropa 90× mais legs por hora

### Cenário: quanto farmar pra ter ~1 Primal?

| Difficulty | Tempo relativo | Legs dropados (média) |
|---|---|---|
| Normal | 1× | 400 (mas demora muuuito) |
| T6 | 10× | 400 (mas em ~1/10 do tempo) |
| **T13** | **52×** | 400 em ~1/52 do tempo |
| **T16** | **90×** | 400 em ~1/90 do tempo |

## "Por que parece que GR alto dá mais Primal por leg?"

⚠️ **Mito comum.** A chance individual de cada leg virar Primal é
**FIXA em 0.25%**. T16 sempre dá 0.25% por leg, independente se você
tá em GR1 ou GR150.

O que muda em GRs altos é o **VOLUME de legendaries dropados**. Mais
legs por hora = mais Primals em valor absoluto, mesmo com taxa fixa.

## Como reconhecer in-game

| Item dropado | Como reconhecer |
|---|---|
| **Normal Legendary** | Halo/aura **laranja** padrão |
| **Ancient** | Halo **laranja-dourado**. Tooltip diz "Ancient" + stats inflados |
| **Primal Ancient** | Halo **VERMELHO** chamativo. Tooltip diz "Primal Ancient" + todos os affixes no máximo |

> Se você dropar um Primal e o halo estiver laranja em vez de vermelho,
> reporta no Discord — pode ser bug visual.

---

*Detalhes técnicos, fórmulas, source code: ver
`notes/server-sugestions/drop/drop-tecnico.md` no nosso GitHub.*
