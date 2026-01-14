# builtin/ambience/systems/ForcedMusicSystems$PlayerAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/systems/ForcedMusicSystems$PlayerAdded.java`

## Types

### class `PlayerAdded`

```java
public class PlayerAdded extends HolderSystem<EntityStore> /* */
```

#### Fields

- `PlayerRef playerRef`
- `UpdateEnvironmentMusic pooledPacket`
- `AmbienceTracker tracker`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getMusicPacket()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

