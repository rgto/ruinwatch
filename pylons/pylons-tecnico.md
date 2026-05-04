# Pylon System — doc técnico

Implementação fiel à mecânica vanilla D3 Season 28 de pylons em
Greater Rifts e Nephalem Rifts. Substitui o comportamento legacy
"todo `_x1_lr_shrine_*` que o MPQ contém vira actor instantaneamente
no scene-load" pela regra **reveal-on-approach** com fórmula de
progressão, cap de 4 por GR, sem duplicatas, e lock no boss spawn.

## Arquitetura

```
Scene.LoadMarkers
   ├── marker é PylonSpawn? (placeholder ou raw shrine SNO em rift floor)
   │     └── World.PylonManager.RegisterSpawnPoint(worldPos)   ← não cria actor
   └── marker normal → ActorFactory.Create + EnterWorld

World.Update(tick)
   └── PylonManager.Update(tick)         (per-floor instance, sweep só)
         └── a cada 4 ticks (~0.16s):
             - calcula progressionFraction (ActiveNephalemProgress / 651)
             - varre SpawnPoints não-burned (DESTE floor)
             - se algum player está dentro de ApproachRadius (100y):
                 - point.Burned = true   (one-shot, vanilla "fog of war")
                 - TryRollSpawn:
                     - GR: consulta Game.RiftPylonState (cap+dedup+boss
                           são RIFT-WIDE, não per-floor); roll → TryClaim
                           atomicamente
                     - Nephalem: chance fixa por ponto, sem cap, sem lock

Game.RiftPylonState  (rift-wide, shared entre TODOS os floors)
   ├── SpawnedCount, SpawnedTypes, ProgressionAtLastSpawn, BossSpawned
   ├── TryClaim(type, progression, max) — atômico, evita race entre floors
   └── Reset() — chamado no OpenNephalem (Normal e GR branches)

DeathPayload (Rift Guardian summon path)
   └── World.PylonManager.NotifyBossSpawned()
         └── State.NotifyBossSpawned()   ← trava rift-wide
```

## Componentes

### `PylonManager` ([MapSystem/PylonManager.cs](src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/PylonManager.cs))
Per-world (per-floor). Stateful per-instance:
- `List<SpawnPoint>` — registrados por `Scene.LoadMarkers` deste floor

Stateless cross-floor — delega pra `Game.RiftPylonState`:
- `SpawnedCount`, `SpawnedTypes`, `ProgressionAtLastSpawn`, `BossSpawned`
- `TryClaim(type, progression, max)` — atomic check-and-update

### `RiftPylonState` ([MapSystem/RiftPylonState.cs](src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/RiftPylonState.cs))
Lives em `Game.RiftPylonState`. Compartilhado entre TODOS os floors do
mesmo rift — corrige o bug de "cap 4 por floor". Resetado em
`Player.OpenNephalem` (ambos os branches Normal e GR), garantindo que
cada novo rift começa em 0/4 com todos os 5 tipos disponíveis.

Constantes:
| Constante | Valor | Propósito |
|---|---|---|
| `ApproachRadius` | 100f | ~1.5 telas, raio que dispara o roll |
| `MaxPerRift` | 4 | Cap absoluto vanilla |
| `MinProgressionGain` | 0.15 | <15% ganho → chance mínima |
| `MaxProgressionGain` | 0.33 | ≥33% ganho → 100% garantido |
| `FloorChance` | 0.05f | Chance baseline (entry pylon a 0%) |
| `SweepEvery` | 4 | Ticks entre sweeps de proximidade |

### `Pylon` actor ([ActorSystem/Implementations/Pylon.cs](src/DiIiS-NA/D3-GameServer/GSSystem/ActorSystem/Implementations/Pylon.cs))
`HandledSNO` para os 6 SNOs (incluindo `_x1_lr_shrine_electrified_tieredrift`,
variant elétrica usada apenas em GRs). `OnTargeted` aplica o buff
correspondente em todos os players num raio de 100f (party-wide).
Lock interno previne dupla activação.

| Tipo | SNO normal | SNO em GR |
|---|---|---|
| Power | `_x1_lr_shrine_damage` | `_x1_lr_shrine_damage` |
| Conduit | `_x1_lr_shrine_electrified` | `_x1_lr_shrine_electrified_tieredrift` |
| Channeling | `_x1_lr_shrine_infinite_casting` | (idem) |
| Shield | `_x1_lr_shrine_invulnerable` | (idem) |
| Speed | `_x1_lr_shrine_run_speed` | (idem) |

### Buffs ([PowerSystem/Implementations/General/PylonBuffs.cs](src/DiIiS-NA/D3-GameServer/GSSystem/PowerSystem/Implementations/General/PylonBuffs.cs))
| Buff | Atributos | Duração |
|---|---|---|
| `PylonPowerBuff` | `Damage_Weapon_Percent_Bonus += 4.0` (vanilla = +400%) | 30s |
| `PylonChannelingBuff` | `Power_Cooldown_Reduction_Percent_All += 0.75` (vanilla −75% CDR), `Resource_Cost_Reduction_Percent_All += 1.0` | 30s |
| `PylonShieldBuff` | `Invulnerable = true` | 30s |
| `PylonSpeedBuff` | `Movement_Scalar_Uncapped_Bonus += 0.25` (uncapped, vanilla), `Attacks_Per_Second_Percent += 0.30` **+ phasing**: tick a cada 0.5s aplica `KnockbackBuff(magnitude=1.5, arc=0.4)` em mobs ≤ 3.5y do player | 30s |
| `PylonConduitBuff` | tick a cada 0.5s: AttackPayload(Lightning, weapon × `effectiveScalar`) num raio de 25y. **`effectiveScalar = ConduitBaseWeaponScalar × (1 + (xpMultiplier(tier) − 1) × ConduitTierScaling)`** quando dentro de GR; só `BaseScalar` em Nephalem/difficulty | 15s |

> Conduit é o único com 15s — vanilla retail.
> Channeling NÃO tem componente de attack/cast speed (esse é o Speed pylon).
> Speed pylon tem MOVE+ATK SPEED, NÃO tem cap de movement.

## Fórmula de chance (GR)

```csharp
// PylonManager.ChanceForGreaterRift(double gainedSinceLast)
if (gained < 0.15)   return 0.05;   // floor
if (gained >= 0.33)  return 1.0;    // guaranteed
double t = (gained - 0.15) / (0.33 - 0.15);
return 0.05 + (1.0 - 0.05) * t;
```

`gained = ProgressionFraction() − progressionAtLastSpawn`

`ProgressionFraction()` mapeia `Game.ActiveNephalemProgress` (escala
0..651) para `[0.0, 1.0]`.

### Por que `progressionAtLastSpawn = -0.10` no init?
Garante que mesmo a 0% de progresso, o "ganho desde o último pylon"
seja 0.10 (>0), permitindo que o entry pylon role com a `FloorChance`
de 5%. Sem o offset negativo, o primeiro ponto sempre rolaria com
chance zero porque `gained == 0`.

## Branch Nephalem (não-Greater)

`PylonManager.TryRollSpawn` detecta `IsGreaterRift == false` e cai no
branch simples:
```csharp
float perPoint = GameModsConfig.Instance.NephalemRift.Pylons.NephalemPerPointChance;
if (_rng.NextDouble() > perPoint) return;
TrySpawn(point, PickRandomType());  // pode duplicar tipo, sem cap
```
Boss spawn não trava — Nephalem rifts permitem pylons após Guardian.

## Hooks

### `Scene.LoadMarkers` — interceptor de markers
[Scene.cs:275](src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/Scene.cs#L275)
adiciona check antes do `ActorFactory.Create`:
```csharp
if (World.IsRiftFloor && IsPylonMarkerSno(sno))
{
    World.PylonManager.RegisterSpawnPoint(marker.PRTransform.Vector3D + Position);
    continue;
}
```
`IsPylonMarkerSno` cobre o placeholder `_markerlocation_tieredriftpylon`
(SNO 428690) **E** os 6 raw shrine SNOs — assim cobre tanto scenes
modernas (que usam o placeholder) quanto scenes antigas (que embutem
o shrine direto).

### `World.Update` — sweep periódica
[World.cs:331](src/DiIiS-NA/D3-GameServer/GSSystem/MapSystem/World.cs#L331)
chama `PylonManager.Update(tickCounter)` no mesmo ciclo de
`BuffManager.Update()` e `PowerManager.Update()`.

### `DeathPayload` — boss-spawn lock
[DeathPayload.cs:683](src/DiIiS-NA/D3-GameServer/GSSystem/PowerSystem/Payloads/DeathPayload.cs#L683)
chama `World.PylonManager?.NotifyBossSpawned()` quando
`ActiveNephalemProgress > 650` (mesmo lugar onde
`ActiveNephalemKilledMobs = true`).

## Configuração

`config.mods.json`:
```json
"NephalemRift": {
  ...
  "Pylons": {
    "NephalemPerPointChance": 0.40,
    "DurationMultiplier": 1.0
  }
}
```

| Knob | Faixa | Default | Efeito |
|---|---|---|---|
| `NephalemPerPointChance` | 0.0..1.0 | 0.40 | Chance por ponto de spawnar pylon em Nephalem rift (não afeta GR — GR usa fórmula vanilla hardcoded) |
| `DurationMultiplier` | 0.1..100.0 (clamp) | 1.0 | Multiplicador da duração de **todos** os pylons. 1.0 = vanilla (Power/Channeling/Shield/Speed = 30s, Conduit = 15s). 5.0 = 5× mais longo (150s/75s). Aplica tanto em GR quanto em Nephalem. |
| `ConduitBaseWeaponScalar` | qualquer (>0 recomendado) | 12.0 | Multiplicador de weapon damage por tick (0.5s) do Conduit no GR1 / fora de GR. Vanilla observado ≈ 12. |
| `ConduitTierScaling` | 0.0..5.0 (clamp) | 1.0 | Quão agressivamente Conduit acompanha HP scaling de mob no GR. 0 = sem escala (fica fraco em GR50+). 1.0 = TTK constante GR1→GR150 (recomendado). 2.0 = Conduit vira "win button" em GR alta. |

Não há knob pro spawn de pylon em GR — as constantes do PylonManager
(cap 4, fórmula 0.15→0.33, FloorChance 5%) são intencionalmente
hardcoded por ser vanilla S28 retail.

## Smoke tests

### GR — vanilla cap
1. Entrar em GR70, dar `!grtier 70`
2. Atravessar todo o piso 1 sem matar (revelar todos os pontos rapidinho)
3. Esperado: ~0–1 pylons (todos rolaram com `FloorChance` 5%, queimaram)
4. Logs `[Pylons] Spawned <type>` no console pra confirmar

### GR — vanilla 100% guaranteed
1. Entrar em GR70
2. Matar mobs sem se mover (fica num corredor curto)
3. Quando hit ~33% de progresso, andar 1 tela
4. Esperado: próximo ponto que descobrir = **garantido pylon** (chance 1.0)

### GR — dedupe + cap
1. Entrar em GR70 longa
2. Continuar até spawnarem 4 pylons (logs)
3. Esperado: 5º ponto descoberto NÃO spawna nada (`spawnedCount >= 4`)
4. Esperado: tipos dos 4 pylons são todos diferentes

### GR — boss lock
1. Empurrar até 99%
2. Confirmar pylons spawnados (digamos, 2 visíveis no minimapa)
3. Forçar boss (matar últimos mobs até 100%)
4. Andar pelo mapa revelando pontos NOVOS
5. Esperado: zero pylons spawnam após boss; logs `[Pylons] Boss spawned ... — pylon spawning locked`
6. Pylons já visíveis continuam clicáveis

### Nephalem — sem cap
1. Entrar em Nephalem rift
2. Atravessar 1–2 pisos completos
3. Esperado: pylons aparecem aleatoriamente, podem repetir tipo, sem cap de 4

### Buff sanity
1. Clicar em cada um dos 5 pylons em GR
2. Power: `Damage_Weapon_Percent_Bonus` sobe +4.0 → dano sai 5× maior
3. Channeling: barra de mana/fúria não esvazia + cooldowns reduzidos a 1/4 (`Power_Cooldown_Reduction_Percent_All` +0.75); attack speed NÃO muda
4. Shield: mob bate em você → 0 dano flutuante
5. Speed: movement scalar +0.25 (uncapped) + attack speed +0.30 + **andar em direção a um pack: mobs voam pra trás como se você atravessasse**
6. Conduit: parado num pack → mobs morrem em ~3 ticks (raios)

### Duration multiplier
1. Setar `Pylons.DurationMultiplier: 5.0` em config + reload
2. Clicar Power Pylon → buff dura 150s em vez de 30s
3. Clicar Conduit → 75s em vez de 15s
4. Voltar pra `1.0` → durações vanilla

### Cross-floor cap (vanilla compliance)
1. Entrar em GR70 com `MaxFloors: 6` na config (ou usar default)
2. Andar pelo floor 1, deixar 4 pylons spawnarem (`!grtier 70` se preciso)
3. Atravessar portal para floor 2
4. Esperado: **zero** novos pylons spawnam, mesmo descobrindo pontos novos
5. Logs do PylonManager: `[Pylons] Spawned ... 4/4 rift-wide` no floor 1; nada no floor 2

### Conduit tier scaling
1. Pegar Conduit no GR1 — anotar dano por tick
2. Pegar Conduit no GR70 — esperado dano ~ `12 × xpMult(70) ≈ 12 × ~120 = ~1440 × weapon`
3. Setar `ConduitTierScaling: 0.0` + reload — Conduit no GR70 volta pra `12 × weapon` (vanilla scalar fixo, fica fraco)
4. Setar `ConduitTierScaling: 2.0` + reload — Conduit no GR70 dobra do scaling padrão

### Admin command `!pylons` — inspeção em runtime

| Comando | Efeito |
|---|---|
| `!pylons` | Mostra resumo: tipo de rift, tier, count rift-wide / 4, tipos já spawnados, progressão atual, BossSpawned, total/burned/pending de spawn-points no floor atual |
| `!pylons points` | Lista cada spawn-point do floor atual com index, status (BURNED/pending) e posição XYZ |
| `!pylons spawn <type>` | Force-spawn pylon na posição do player (`power`/`conduit`/`channeling`/`shield`/`speed`). Bypassa o cap rift-wide — útil pra testar buffs isoladamente |
| `!pylons reset` | Limpa `RiftPylonState` (counter=0, types=∅, BossSpawned=false). NÃO despawna actors já no chão — só zera o gate pro próximo TryClaim |

Smoke test do command:
1. Entrar em GR70, spawnar 2 pylons normalmente → `!pylons` mostra 2/4 + tipos
2. `!pylons points` mostra X burned + Y pending
3. `!pylons spawn shield` na frente do char → Shield aparece
4. `!pylons reset` → próximo `!pylons` mostra 0/4 e tipos vazios
5. Sair do rift e entrar em outro → `OpenNephalem` chama `Reset()` automaticamente

## Limitações conhecidas

1. **Speed Pylon phasing — implementação por knockback** (não pelo
   client-side collision toggle). A cada 0.5s o `Update()` do
   `PylonSpeedBuff` empurra mobs num raio de 3.5y do player com
   knockback mínimo (`magnitude=1.5`, arc baixo). Vantagens:
   reaproveita `KnockbackBuff` testado, naturalmente respeita
   navmesh (`CheckLocationForFlag` no Apply), e o stack-swallow do
   `KnockbackBuff` evita pile-up se o mob ainda tá no meio de um
   knockback anterior. Desvantagens: visualmente os mobs "caem" em
   vez de só serem deslocados — em GRs com pack denso pode parecer
   um pouco caótico mas o gameplay objetivo (player não trava em
   mob) está garantido.
2. **Players late-joining** numa GR não recebem o buff de pylons já
   ativados antes de eles entrarem no raio de 100f no momento do clique
   — mesma limitação dos shrines normais.
3. **Sem replicação visual de "queimou ponto"** — os pontos burned são
   server-only; o cliente nunca soube que existiam, então não precisa
   ser informado.

## Roadmap

### Concluído
- [x] PylonManager per-world com fog-of-war + chance formula
- [x] Cap 4 por GR + dedupe de tipos
- [x] Boss spawn locks GR pylons
- [x] Pylon actor com 5 buffs distintos
- [x] Hook em Scene.LoadMarkers (placeholder + 6 raw shrine SNOs)
- [x] Branch Nephalem com chance fixa por ponto
- [x] Config knob `NephalemPerPointChance`
- [x] **`ImplementsPowerSNO` em todos os 5 buffs** (ícone de buff
      aparece no client — Pages_Buff_Damage/Electrified/Infinite_Casting/
      Invulnerable/Run_Speed)
- [x] **Config knob `DurationMultiplier`** — escala duração de todos
      os pylons (default 1.0 = vanilla, eventos podem usar 5×)
- [x] **Speed Pylon phasing** — mobs no caminho do player são
      empurrados por knockback automaticamente (a cada 0.5s, raio 3.5y)
- [x] **Cap 4 RIFT-WIDE** (não per-floor) — `Game.RiftPylonState` com
      `TryClaim` atômico evita races entre PylonManagers de floors
      diferentes; reset em `Player.OpenNephalem` em ambos os branches.
- [x] **Conduit tier-scaled damage** — escala via
      `BaseWeaponScalar × (1 + (xpMult(tier) − 1) × TierScaling)`,
      proxy fiel pra HP scaling vanilla (TTK constante GR1→GR150).
      Ambos parâmetros configuráveis.

- [x] **Admin command `!pylons`** ([PylonsCommand.cs](src/DiIiS-NA/D3-GameServer/CommandManager/Commands/PylonsCommand.cs))
      — inspeção runtime do `RiftPylonState` + spawn pontos do floor + force-spawn + reset.

### Pendente / Opcional
*(nada relevante no momento)*

## Histórico

**Antes (legacy):**
- Todo marker `_x1_lr_shrine_*` em rift scene virava actor instantâneo
  via `ActorFactory.Create` → `Shrine` (que só conhece 4 SNOs do mundo
  campanha, então caía no `default` aplicando ShrineEnlightenedBuff
  pra TODOS os pylons — XP buff em vez de Power/Shield/Speed)
- Sem cap, sem dedupe, sem progression scaling, sem fog of war
- Conduit/Power/Shield literalmente "não tinham implementação" (comment
  em `AltarPotionBuffs.cs:126` confirmava)

**Agora (vanilla S28):**
- PylonManager controla 100% do spawn
- 5 buffs específicos por tipo, durações vanilla (Conduit 15s, resto 30s)
- Cap 4 + dedupe + boss-lock + reveal-on-approach
- Branch separado Nephalem (RNG simples)
