# server/npc/corecomponents/entity/filters/EntityFilterViewSector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterViewSector.java`

## Types

### class `EntityFilterViewSector`

```java
public class EntityFilterViewSector extends EntityFilterBase
```

#### Fields

- `int COST`  
  _final_
- `HeadRotation headRotationComponent`
- `Vector3d position`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `float viewCone`  
  _final_

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterViewSector(@Nonnull BuilderEntityFilterViewSector builder, @Nonnull BuilderSupport support)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getViewSectorRadians(support)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_

