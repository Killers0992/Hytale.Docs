# server/core/universe/system/WorldConfigSaveSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/system/WorldConfigSaveSystem.java`

## Types

### class `WorldConfigSaveSystem`

```java
public class WorldConfigSaveSystem extends DelayedSystem<EntityStore> /* */
```

#### Fields

- `World world`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `void delayedTick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **ctor** `join()`
- **method** `CompletableFuture<Void> saveWorldConfigAndResources(@Nonnull World world)`  
  _static_
- **ctor** `super(10.0F)`
- **method** `public WorldConfigSaveSystem()`

