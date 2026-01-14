# builtin/instances/removal/RemovalSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/removal/RemovalSystem.java`

## Types

### class `RemovalSystem`

```java
public class RemovalSystem extends TickingSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore>
```

#### Fields

- `InstanceWorldConfig config`
- `InstanceDataResource data`
- `return false`
- `return false`
- `RemovalCondition[] removalConditions`
- `boolean shouldRemove`
- `return shouldRemove`
- `World world`

#### Methods / Constructors

- **ctor** `for(RemovalCondition cond : removalConditions)`
- **ctor** `getRemovalConditions()`
- **ctor** `getWorld()`
- **ctor** `setRemoving(true)`
- **method** `boolean shouldRemoveWorld(@Nonnull Store<ChunkStore> store)`  
  _static_
- **ctor** `shouldRemoveWorld(store)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_

