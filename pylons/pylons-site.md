# Pylons — guia para os players

Pylons (pilares) são as estruturas brilhantes que aparecem no chão das
**Fendas Maiores (GR)** e **Fendas Nephalem**. Cada um dá um buff
poderoso de curta duração para você e seu grupo. Esse doc explica como
**eles aparecem**, **quantos esperar**, e **como o servidor decide**
spawnar (ou não) cada um.

---

## Os 5 Pylons

| Pylon | Cor | Efeito | Duração |
|---|---|---|---|
| **Power** (Poder) | Vermelho | **+400% de dano** (você bate 5× mais forte) — por isso é o pylon clássico de "guardar pro boss" | 30s |
| **Conduit** (Raio) | Amarelo elétrico | Você fica eletrificado e **frita tudo num raio enorme** automaticamente (dano de raio escala com sua arma) | 15s |
| **Channeling** (Canalização) | Azul/branco | **−75% de cooldown** em todas as habilidades **+** custo de recurso = 0 (mana/fúria/ódio infinitos) | 30s |
| **Shield** (Escudo) | Dourado | **Invulnerável** — não toma dano de nada | 30s |
| **Speed** (Velocidade) | Verde | **+25% movimento** (estoura o cap normal de gear) **+ 30% velocidade de ataque** + **atravessa monstros** (eles são empurrados pra fora do seu caminho) | 30s |

> O efeito é **party-wide**: se um membro do grupo clicar, todos no
> raio (~100 yards) ganham o buff.

> ⚙️ **Modo evento:** o admin do servidor pode ajustar uma config
> `DurationMultiplier` que multiplica a duração de **todos** os pylons.
> Em eventos especiais isso pode estar em 2× ou 5× (Power dura 60s ou
> 150s em vez de 30s, Conduit dura 30s ou 75s, etc). Em jogo padrão
> é sempre 1× (vanilla).

---

## Quantos Pylons aparecem por Fenda Maior?

| Limite | Valor | Por que |
|---|---|---|
| **Mínimo prático** | 2 | Se você revelar bastante mapa, em GR longa quase sempre vê 2+ |
| **Máximo absoluto** | **4** | Trava do servidor — vanilla D3, sem exceção |
| **Sem repetição** | Cada tipo só pode dropar 1× por GR | Se você já viu Power, não vai ver outro Power na mesma fenda |

> **Não existe GR com 5 pylons.** Se um dia aparecer, é bug — reporta.

---

## Como o servidor decide spawnar um Pylon

Aqui está o ponto que confunde muita gente. **Pylons não estão
pré-colocados no mapa.** O mapa tem **dezenas de "pontos candidatos"
invisíveis**, e o servidor decide na hora se vira pylon ou não, baseado
em **quanto progresso da fenda você ganhou desde o último pylon**.

### A regra simples
- O jogo "tenta" te dar 1 pylon a cada **25–33% de progresso** da fenda.
- Se você matou muito mob num trecho sem revelar mapa, o **próximo
  ponto que descobrir tem chance ALTA** de virar pylon.
- Se você revelou muito mapa correndo sem matar nada, os pontos vão
  aparecer mas a chance de virar pylon é **bem baixa**.

### A fórmula (em números)
| Progresso ganho desde o último pylon | Chance no próximo ponto revelado |
|---|---|
| 0% (no início) | ~5% (chance "de graça") |
| < 15% | ~5% (mínimo) |
| 15% → 33% | sobe gradualmente de 5% até 100% |
| ≥ 33% | **100% garantido** |

### "Fog of War" — uma vez visto, queimou
Cada ponto candidato só rola UMA vez. Quando você passa perto (~1.5
telas), o servidor:
1. Joga o RNG com a fórmula acima.
2. **Acertou** → spawna o pylon ali, fica no minimapa.
3. **Errou** → o ponto vira "queimado" e nunca mais pode produzir
   pylon nessa fenda.

> Por isso "voltar atrás procurando pylon" é inútil — pontos que você
> já passou perto já queimaram.

---

## A regra do Rift Guardian (boss)

No exato segundo que a fenda chega a **100%** e o **Rift Guardian
spawna**, o servidor **trava permanentemente** o spawn de novos pylons.

**Mas atenção:** pylons **já revelados antes dos 100% ficam lá.** Esse
é o truque clássico do meta:

> Reveler um Power Pylon aos 95%, **não clicar**, ir matar mais mobs
> até 100%, spawnar o boss perto do pylon, e **só então** clicar no
> Power → mata o boss em segundos.

Funciona aqui igualzinho ao retail.

---

## Fendas Nephalem (não-Greater) — regra diferente

Em Fendas Nephalem normais (de farm), o sistema é **mais simples**:
- **Não tem cap de 4**, não tem "no duplicates", não tem boss-lock.
- Cada ponto candidato tem uma chance fixa de ~40% de virar pylon.
- Por isso você **pode achar 3 Power pylons** numa Nephalem rift, ou
  nenhum pylon — é RNG puro.

Pylons em Nephalem **continuam spawnando mesmo depois do Guardian** —
isso é vanilla.

---

## "Não tô vendo pylon nenhum no minimapa, é bug?"

Provavelmente **não**. Cenários comuns:

| Sintoma | Causa provável |
|---|---|
| Chegou em 100% e zero pylon revelado | Você matou tudo em pontos curtos demais — todos os candidatos queimaram com chance baixa. Azar. |
| Vê 1 pylon e nada mais | Você ganhou progresso em surtos — depois do primeiro pylon, andou pouco antes de chegar nos próximos pontos. |
| Vê 4 pylons já no GR 80 | Você está jogando o "ideal": revelar mapa em paralelo com matar mobs, distribuindo progresso entre pontos. |

**Dica de macro-gameplay (vanilla):** não corra revelando o mapa todo
antes de matar — mate em ondas, e revele um pedaço novo a cada 25–30%
de progresso. Isso maximiza pylons.

---

## TL;DR (para os apressados)

- 5 tipos de pylon: **Power / Conduit / Channeling / Shield / Speed**
- **GR**: máx 4, sem repetir tipo, trava no boss spawn
- **Nephalem**: RNG puro por ponto, sem cap
- Pylons aparecem **conforme você se aproxima** dos pontos do mapa
- A chance escala com **quanto progresso ganhou desde o último pylon**
- Pylon revelado antes do boss continua lá após o boss spawnar (truque!)
