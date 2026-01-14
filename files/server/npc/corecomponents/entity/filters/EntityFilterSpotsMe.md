# server/npc/corecomponents/entity/filters/EntityFilterSpotsMe.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterSpotsMe.java`

## Types

### class `EntityFilterSpotsMe`

```java
public class EntityFilterSpotsMe extends EntityFilterBase
```

#### Fields

- `int COST`  
  _final_
- `return false`
- `HeadRotation headRotationComponent`
- `HeadRotation headRotationComponent`
- `Vector3d position`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `TransformComponent targetTransformComponent`
- `boolean testLineOfSight`  
  _final_
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `Vector3d view`  
  _final_
- `float viewAngle`  
  _final_
- `ViewTest viewTest`  
  _final_

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterSpotsMe(@Nonnull BuilderEntityFilterSpotsMe builder)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getViewAngle()`
- **ctor** `getViewTest()`
- **method** `boolean inViewCone(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `boolean inViewSector(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `boolean inViewTest(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `normalize()`
- **ctor** `switch(this.viewTest)`
- **ctor** `testLineOfSight()`
- **method** `new Vector3d()`

