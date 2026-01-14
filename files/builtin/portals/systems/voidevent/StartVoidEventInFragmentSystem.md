# builtin/portals/systems/voidevent/StartVoidEventInFragmentSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/voidevent/StartVoidEventInFragmentSystem.java`

## Types

### class `StartVoidEventInFragmentSystem`

```java
public class StartVoidEventInFragmentSystem extends DelayedSystem<EntityStore>
```

#### Fields

- `int elapsedSeconds`
- `boolean exists`
- `Holder<EntityStore> holder`
- `PortalWorld portalWorld`
- `boolean shouldExist`
- `int shouldStartAfter`
- `Ref<EntityStore> spawnedEventRef`
- `int timeLimitSeconds`
- `VoidEventConfig voidEventConfig`
- `Ref<EntityStore> voidEventRef`
- `World world`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `void delayedTick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `getShouldStartAfterSeconds(timeLimitSeconds)`
- **ctor** `getTimeLimitSeconds()`
- **ctor** `getVoidEventConfig()`
- **ctor** `getVoidEventRef()`
- **ctor** `getWorld()`
- **ctor** `if(exists && !shouldExist)`
- **ctor** `if(shouldExist && !exists)`
- **ctor** `newHolder()`
- **ctor** `removeEntity(voidEventRef, RemoveReason.REMOVE)`
- **ctor** `setVoidEventRef(spawnedEventRef)`
- **method** `public StartVoidEventInFragmentSystem()`
- **ctor** `super(1.0F)`

