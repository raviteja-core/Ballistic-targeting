# Ballistic Targeting Demo — Architecture Notes

A small third-person combat vertical slice built in Unreal Engine 5 (C++), designed
to demonstrate real-time 3D math, component-based OOP, and hand-written gameplay
logic — not template reskinning.

## What it demonstrates

| Requirement | Where |
|---|---|
| Unreal Engine C++ | Every class below is C++; Blueprints (if used) only wrap them for content, never contain logic |
| 3D Mathematics | `AProjectile::LaunchAtTarget` solves initial velocity from displacement, gravity, and time |
| OOP | `UHealthComponent` / `UTargetingComponent` are composed onto actors, not inherited |
| Gameplay logic | `ABaseEnemy` runs a hand-rolled finite state machine |
| Asset integration | Any mesh/skeleton can be dropped onto these components via Blueprint child classes |

## Architecture

```
UHealthComponent      <- attached to Player AND ABaseEnemy (reused, not duplicated)
UTargetingComponent    <- attached to Player, finds nearest ABaseEnemy
IInteractable          <- interface, implemented by any pickup actor
AProjectile            <- spawned by player on fire, damages whatever it hits
ABaseEnemy             <- ACharacter + HealthComponent + its own FSM
```

The core design decision is **composition over inheritance**: instead of one
`APlayerCharacter` and one `AEnemyCharacter` each re-implementing health, both
just attach a `UHealthComponent`. Anything in the level — a barrel, a turret, the
player, an enemy — becomes damageable by attaching the same component.

## The math, explained

`AProjectile::LaunchAtTarget` solves the standard constant-acceleration
kinematics equation for velocity, given a known displacement and flight time:

```
displacement = velocity * t + 0.5 * gravity * t^2
velocity     = (displacement - 0.5 * gravity * t^2) / t
```

This is deliberately **not** a call to Epic's built-in
`UGameplayStatics::SuggestProjectileVelocity` — writing it by hand is what proves
you understand the underlying physics rather than just knowing which engine
function to call. (Worth saying exactly that in the interview — and mentioning
you know the built-in exists and would use it in production for its extra edge
cases like impossible trajectories.)

`UTargetingComponent::FindNearestTarget` compares **squared** distances
(`FVector::DistSquared`) rather than actual distances, avoiding an unnecessary
`sqrt` per candidate actor per call — a small but real optimization.

## What I'd add with more time

Say this proactively in the interview — it shows you know the limits of what you
built, not just what you built:

- Replace the hand-rolled FSM with a **Behavior Tree + Blackboard** once there's
  more than one or two enemy types, for designer-editable behavior without
  recompiling.
- Replace the class-based target search with a **UE Gameplay Ability System**
  (GAS) if this needed to scale to many ability types or multiplayer.
- Add a proper **object pool** for projectiles instead of `Destroy()`/spawn each
  time, to avoid GC churn at high fire rates.
- **Navmesh-based chase** (`AIController` + `MoveToActor`) instead of raw
  `AddMovementInput` toward the player, so enemies path around obstacles.

## Files

- `HealthComponent.h/.cpp` — reusable damage/death component
- `Interactable.h` — UE-style dual-class interface
- `TargetingComponent.h/.cpp` — nearest-target search
- `Projectile.h/.cpp` — ballistic velocity math + damage on hit
- `BaseEnemy.h/.cpp` — hand-rolled FSM enemy

See `SETUP_GUIDE.md` for the hour-by-hour plan to get this running today.
