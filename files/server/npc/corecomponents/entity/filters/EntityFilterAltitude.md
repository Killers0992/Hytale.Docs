# server/npc/corecomponents/entity/filters/EntityFilterAltitude.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterAltitude.java`

## Types

### class `EntityFilterAltitude`

```java
public class EntityFilterAltitude extends EntityFilterBase
```

#### Fields

- `double[] altitudeRange`  
  _final_
- `int COST`  
  _final_
- `double heightOverGround`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `MotionController targetActiveMotionController`
- `NPCEntity targetNpcComponent`

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterAltitude(@Nonnull BuilderEntityFilterAltitude builder, @Nonnull BuilderSupport support)`
- **ctor** `getActiveMotionController()`
- **ctor** `getAltitudeRange(support)`
- **ctor** `getComponent(targetRef, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getHeightOverGround()`
- **ctor** `if(targetNpcComponent != null)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `return(heightOverGround >= this.altitudeRange[0] && heightOverGround <= this.altitudeRange[1])`

