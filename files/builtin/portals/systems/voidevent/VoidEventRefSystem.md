# builtin/portals/systems/voidevent/VoidEventRefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/voidevent/VoidEventRefSystem.java`

## Types

### class `VoidEventRefSystem`

```java
final class VoidEventRefSystem extends RefSystem<EntityStore>
```

#### Fields

- `VoidEventStage activeStage`
- `AmbienceResource ambienceResource`
- `AmbienceResource ambienceResource`
- `String forcedMusic`
- `String forcedMusic`
- `PortalWorld portalWorld`
- `PortalWorld portalWorld`
- `VoidEvent voidEvent`
- `VoidEventConfig voidEventConfig`
- `VoidEventConfig voidEventConfig`
- `World world`

#### Methods / Constructors

- **ctor** `getActiveStage()`
- **ctor** `getComponentType()`
- **ctor** `getMusicAmbienceFX()`
- **ctor** `getMusicAmbienceFX()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getVoidEventConfig()`
- **ctor** `getVoidEventConfig()`
- **ctor** `getWorld()`
- **ctor** `if(forcedMusic != null)`
- **ctor** `if(forcedMusic != null)`
- **ctor** `if(activeStage != null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setActiveStage(null)`
- **ctor** `setForcedMusicAmbience(forcedMusic)`
- **ctor** `setForcedMusicAmbience(null)`
- **ctor** `stopStage(activeStage, world, store, commandBuffer)`

