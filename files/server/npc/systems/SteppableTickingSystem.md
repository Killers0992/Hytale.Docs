# server/npc/systems/SteppableTickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SteppableTickingSystem.java`

## Types

### class `SteppableTickingSystem`

```java
abstract class SteppableTickingSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Frozen frozenComponent`
- `Frozen> frozenComponentType`
- `StepComponent stepComponent`
- `StepComponent> stepComponentType`
- `float tickLength`
- `World world`

#### Methods / Constructors

- **ctor** `getComponent(index, this.frozenComponentType)`
- **ctor** `getComponent(index, this.stepComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getTickLength()`
- **ctor** `getWorld()`
- **ctor** `steppedTick(tickLength, index, archetypeChunk, store, commandBuffer)`
- **method** `void steppedTick(float paramFloat, int paramInt, @Nonnull ArchetypeChunk<EntityStore> paramArchetypeChunk, @Nonnull Store<EntityStore> paramStore, @Nonnull CommandBuffer<EntityStore> paramCommandBuffer)`  
  _abstract_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

