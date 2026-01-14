# server/core/modules/entity/livingentity/LivingEntityEffectClearChangesSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/livingentity/LivingEntityEffectClearChangesSystem.java`

## Types

### class `LivingEntityEffectClearChangesSystem`

```java
public class LivingEntityEffectClearChangesSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EffectControllerComponent effectControllerComponent`

#### Methods / Constructors

- **ctor** `clearChanges()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

