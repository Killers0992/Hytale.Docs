# server/npc/corecomponents/entity/filters/EntityFilterHeightDifference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterHeightDifference.java`

## Types

### class `EntityFilterHeightDifference`

```java
public class EntityFilterHeightDifference extends EntityFilterBase
```

#### Fields

- `BoundingBox> BOUNDING_BOX_COMPONENT_TYPE`
- `Box box`
- `int COST`  
  _final_
- `return false`
- `double[] heightDifference`
- `double maxHeightDifference`  
  _final_
- `double maxY`
- `double minHeightDifference`  
  _final_
- `double minY`
- `ModelComponent> MODEL_COMPONENT_TYPE`
- `double posY`
- `BoundingBox targetBoundingBoxComponent`
- `float targetEyeHeight`
- `ModelComponent targetModelComponent`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `double targetY`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `boolean useEyePosition`  
  _final_

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterHeightDifference(@Nonnull BuilderEntityFilterHeightDifference builder, @Nonnull BuilderSupport support)`
- **ctor** `getBoundingBox()`
- **ctor** `getComponent(targetRef, BOUNDING_BOX_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, MODEL_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getHeightDifference(support)`
- **ctor** `getPosition()`
- **ctor** `if(this.useEyePosition)`
- **ctor** `isUseEyePosition(support)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `return(minY - posY < this.maxHeightDifference && maxY - posY > this.minHeightDifference)`

