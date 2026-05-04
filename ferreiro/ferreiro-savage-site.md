# Salvage do Ferreiro Haedrig Eamon — guia pros players

Como funciona reciclar (Salvage) items com o **Haedrig Eamon**, o Ferreiro
do nosso servidor (Season 28).

## TL;DR

- **Salvage = reciclar** items que você não quer mais → vira material de craft
- Sistema **unificado** (Season 28): qualquer level usa os mesmos materiais modernos
- Quanto mais raro o item, melhor o material:
  Magic → Arcane Dust, Rare → Veiled Crystal, Legendary → Forgotten Soul, Primal → Primordial Ashes
- Items **equipados não podem** ser reciclados (proteção contra acidente)
- **Gemas socketadas voltam** pro inventory ao reciclar
- Pode salvageAR **um por um** OU **tudo por tier** (Magic/Rare bulk)

## Como abrir

1. Vá pro Hub (Tristram, Bastion's Keep ou Westmarch)
2. Procure o **Haedrig Eamon** — o Blacksmith (visual de ferreiro com bigode)
3. Clique nele
4. Escolha a aba **"Salvage"** (à direita do "Craft")
5. Clique nos items que quer reciclar OU use os botões "Salvage All" pra
   limpar tudo de um tier

## Tabela de materiais

Sistema **unificado moderno** — não tem mais distinção entre items low-level
e items level 60+. Todo item dropa os materiais Season 28:

| Tier do item | Material que recebe | Quantidade base |
|---|---|---|
| **Common** (branco / cinza) | Reusable Parts | **8 a 10** |
| **Magic** (azul) | Arcane Dust | **1 a 4** |
| **Rare** (amarelo) | Veiled Crystal | **1** (fixo) |
| **Legendary** (laranja) | **Forgotten Soul** + Veiled Crystal | 1× soul + 1 crystal |
| **Ancient Legendary** | **Forgotten Soul (3×)** + Veiled Crystal | 3× soul + 1 crystal |
| **Primal Ancient** (vermelho) | **Primordial Ashes** | **55×** ashes |

> **Crafted items** (que você criou no próprio Blacksmith antes) reciclam
> dando **1/4 do material** — então pensa duas vezes antes de craftar item
> ruim só pra reciclar depois.

## Mecânicas importantes

### Gemas voltam pro inventory

Se você reciclar um item com gemas socketadas, **as gemas voltam pro seu
inventory** automaticamente — não perde nada. Funciona com até 3 gemas
socketadas (FirstGem, SecondGem, ThirdGem).

### Items equipados NÃO podem ser reciclados

Proteção pra você não acidentalmente reciclar a sua arma principal.
**Tira do equip primeiro**, depois salvage.

### Salvage All — bulk de Magic/Rare

No UI do Blacksmith tem botões **"Salvage All Magic"** e **"Salvage All Rare"**
que reciclam **todos os items daquele tier** que estão no seu inventory de
uma vez.

⚠️ **Cuidado:** isso recicla TUDO daquele tier sem confirmar item por item.
Se você tem um yellow rare especial que quer guardar, **tira ele do
inventory** (joga no Stash) antes de clicar Salvage All Rare.

⚠️ **Não tem Salvage All Legendary** — pra reciclar legendaries em massa,
você precisa clicar em cada um manualmente. (Vai ter no futuro.)

### Items que NÃO são reciclados pelo "Salvage All Common"

O bulk salvage de items comuns **pula automaticamente** items cujo nome
contém:
- `potion` (poções)
- `gem` (gemas — incluindo legendary gems)
- `book` (livros e tomes)
- `plan` (crafting plans)
- `key` (chaves de bossfight)
- `horadric` (Horadric items)
- `dye` (dyes pra transmog)

Então pode usar bulk salvage tranquilo sem medo de perder consumíveis.

## Materiais e pra que servem

| Material | Pra que serve |
|---|---|
| **Reusable Parts** | Receitas básicas do Blacksmith |
| **Arcane Dust** | Receitas magic + Enchanting (Mystic) |
| **Veiled Crystal** | Receitas rare + crafting de Hellfire materials |
| **Forgotten Soul** | Crafting de Legendaries no Blacksmith + Cube recipes |
| **Primordial Ashes** | Reroll de Primal Ancient stats no Cube |

## Estratégias de farm

### Quero farmar Forgotten Souls

1. Foca em farmar **Greater Rifts** ou **Bounties** — qualquer atividade
   que dropa muitos legendaries
2. Volta pro Hub com inventory cheio
3. Salvage cada legendary individualmente no Blacksmith
4. Cada vanilla legendary = 1 Forgotten Soul
5. Cada Ancient legendary = **3 Forgotten Souls**
6. Em difficulty alta, items que você não vai usar viram material rapidinho

### Quero farmar Primordial Ashes

1. Caça **Primal Ancient** legendaries — só dropam depois de você ter
   completado pelo menos uma vez um **GR70 solo** (unlock account-wide)
2. Depois do unlock, a chance de cada legendary virar Primal é **fixa
   (~0.25%)** — NÃO aumenta com tier de GR mais alto
3. Mas GRs altos dropam **mais legendaries por run**, então em valor
   absoluto você vê mais Primals só pelo volume
4. Cada Primal salvage = 55 Primordial Ashes
5. Boss kills + Greed também são boas fontes (mesma chance fixa)

### Não vale a pena

- Salvage **crafted items** (você só recupera 1/4 do material)
- Salvage **white commons em endgame** (Reusable Parts são fáceis de encontrar)

## Por que reciclar?

- **Limpa o inventory** sem perder valor (vs vendor que dá só gold)
- **Forgotten Souls** são essenciais pra craftar Legendaries no Cube
- **Veiled Crystals** são pré-requisito pra Hellfire Amulet/Ring crafting
- **Primordial Ashes** são essenciais pra reroll de Primal stats no Cube

## Em desenvolvimento

- "Salvage All Legendary" bulk não tem ainda — clicar um por um por enquanto
- Tabs **Enchant** (Mystic), **Reforge** (Cube) e **Transmog** ainda não funcionam pelo Blacksmith

---

*Detalhes técnicos, fórmulas, source code: ver
`notes/server-sugestions/ferreiro/ferreiro-savage-tecnico.md` no nosso GitHub.*
