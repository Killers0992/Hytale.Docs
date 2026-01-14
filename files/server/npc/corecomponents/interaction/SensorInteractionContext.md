# server/npc/corecomponents/interaction/SensorInteractionContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/interaction/SensorInteractionContext.java`

## Types

### class `SensorInteractionContext`

```java
public class SensorInteractionContext extends SensorBase
```

#### Fields

- `return false`
- `return false`
- `return false`
- `String interactionContext`  
  _final_
- `return null`
- `Ref<EntityStore> target`
- `Archetype<EntityStore> targetArchetype`

#### Methods / Constructors

- **ctor** `getArchetype(target)`
- **ctor** `getInteractionContext(support)`
- **ctor** `getInteractionIterationTarget()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `hasContextualInteraction(target, this.interactionContext)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public SensorInteractionContext(@Nonnull BuilderSensorInteractionContext builder, @Nonnull BuilderSupport support)`

