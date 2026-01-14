# builtin/portals/systems/voidevent/VoidEventStagesSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/systems/voidevent/VoidEventStagesSystem.java`

## Types

### class `VoidEventStagesSystem`

```java
public class VoidEventStagesSystem extends DelayedEntitySystem<EntityStore>
```

#### Fields

- `VoidEventStage currentStage`
- `VoidEventStage desiredStage`
- `int elapsedSecondsInEvent`
- `double elapsedSecondsInPortal`
- `Ref<EntityStore> eventRef`
- `String forcedWeatherId`
- `String forcedWeatherId`
- `int i`
- `return null`
- `PortalWorld portalWorld`
- `stage SecondsInto`
- `stage SecondsInto`
- `int shouldStartAfter`
- `VoidEventStage stage`
- `return stage`
- `List<VoidEventStage> stages`
- `int timeLimitSeconds`
- `VoidEvent voidEvent`
- `VoidEventConfig voidEventConfig`
- `WeatherResource weatherResource`
- `WeatherResource weatherResource`
- `World world`

#### Methods / Constructors

- **ctor** `computeAppropriateStage(voidEventConfig, elapsedSecondsInEvent)`
- **method** `VoidEventStage computeAppropriateStage(VoidEventConfig config, int elapsedSeconds)`  
  _private_
- **ctor** `get(i)`
- **ctor** `getActiveStage()`
- **ctor** `getComponentType()`
- **ctor** `getElapsedSeconds(world)`
- **ctor** `getForcedWeatherId()`
- **ctor** `getForcedWeatherId()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getShouldStartAfterSeconds(timeLimitSeconds)`
- **ctor** `getStagesSortedByStartTime()`
- **ctor** `getTimeLimitSeconds()`
- **ctor** `getVoidEventConfig()`
- **ctor** `getVoidEventRef()`
- **ctor** `getWorld()`
- **ctor** `if(currentStage != null)`
- **ctor** `if(desiredStage != null)`
- **ctor** `if(forcedWeatherId != null)`
- **ctor** `if(forcedWeatherId != null)`
- **ctor** `max(0.0D, elapsedSecondsInPortal - shouldStartAfter)`
- **ctor** `setActiveStage(desiredStage)`
- **ctor** `setForcedWeather(forcedWeatherId)`
- **ctor** `setForcedWeather(null)`
- **ctor** `startStage(desiredStage, world, store, commandBuffer)`
- **method** `void startStage(VoidEventStage stage, World world, Store<EntityStore> store, CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `stopStage(currentStage, world, store, commandBuffer)`
- **method** `void stopStage(VoidEventStage stage, World world, Store<EntityStore> store, CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `super(1.5F)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public VoidEventStagesSystem()`

