# server/core/modules/entity/stamina/StaminaSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/stamina/StaminaSystems.java`

## Types

### class `StaminaSystems`

```java
public class StaminaSystems
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityStatMap> entityStatMapComponentType`
- `return false`
- `GameplayConfig gameplayConfig`
- `MovementStatesComponent movementStates`
- `MovementStatesComponent> movementStatesComponentType`
- `Player> playerComponentType`
- `Query<EntityStore> query`  
  _final_
- `SprintStaminaRegenDelay regenDelay`
- `StaminaGameplayConfig.SprintRegenDelayConfig regenDelay`
- `SprintStaminaRegenDelay resource`
- `SprintStaminaRegenDelay> sprintRegenDelayResourceType`
- `StaminaGameplayConfig staminaConfig`
- `EntityStatMap statMap`
- `EntityStatValue statValue`

#### Methods / Constructors

- **ctor** `get(StaminaGameplayConfig.class)`
- **ctor** `getComponent(index, this.movementStatesComponentType)`
- **ctor** `getComponent(index, this.entityStatMapComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getGameplayConfig()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.sprintRegenDelayResourceType)`
- **ctor** `getResource(this.sprintRegenDelayResourceType)`
- **ctor** `getResourceType()`
- **ctor** `getSprintRegenDelay()`
- **ctor** `hasDelay()`
- **ctor** `hasDelay()`
- **ctor** `markEmpty()`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `boolean updateResource(@Nonnull Store<EntityStore> store)`  
  _protected_

### class `SprintStaminaEffectSystem`

```java
static class SprintStaminaEffectSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityStatMap> entityStatMapComponentType`
- `return false`
- `GameplayConfig gameplayConfig`
- `MovementStatesComponent movementStates`
- `MovementStatesComponent> movementStatesComponentType`
- `Player> playerComponentType`
- `Query<EntityStore> query`  
  _final_
- `SprintStaminaRegenDelay regenDelay`
- `StaminaGameplayConfig.SprintRegenDelayConfig regenDelay`
- `SprintStaminaRegenDelay resource`
- `SprintStaminaRegenDelay> sprintRegenDelayResourceType`
- `StaminaGameplayConfig staminaConfig`
- `EntityStatMap statMap`
- `EntityStatValue statValue`

#### Methods / Constructors

- **ctor** `get(StaminaGameplayConfig.class)`
- **ctor** `getComponent(index, this.movementStatesComponentType)`
- **ctor** `getComponent(index, this.entityStatMapComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getGameplayConfig()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.sprintRegenDelayResourceType)`
- **ctor** `getResource(this.sprintRegenDelayResourceType)`
- **ctor** `getResourceType()`
- **ctor** `getSprintRegenDelay()`
- **ctor** `hasDelay()`
- **ctor** `hasDelay()`
- **ctor** `markEmpty()`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `boolean updateResource(@Nonnull Store<EntityStore> store)`  
  _protected_

