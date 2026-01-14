# server/npc/corecomponents/audiovisual/ActionSpawnParticles.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/audiovisual/ActionSpawnParticles.java`

## Types

### class `ActionSpawnParticles`

```java
public class ActionSpawnParticles extends ActionBase
```

#### Fields

- `Vector3d offset`  
  _final_
- `String particleSystem`  
  _final_
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `double range`  
  _final_
- `ObjectList<Ref<EntityStore>> results`
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **method** `public ActionSpawnParticles(@Nonnull BuilderActionSpawnParticles builder, @Nonnull BuilderSupport support)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getOffset()`
- **ctor** `getParticleSystem(support)`
- **ctor** `getRange()`
- **ctor** `getThreadLocalReferenceList()`

