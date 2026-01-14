# server/npc/corecomponents/items/SensorDroppedItem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/items/SensorDroppedItem.java`

## Types

### class `SensorDroppedItem`

```java
public class SensorDroppedItem extends SensorBase
```

#### Fields

- `Attitude attitude`
- `EnumSet<Attitude> attitudes`  
  _final_
- `Ref<EntityStore> droppedItem`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean hasLineOfSight`  
  _final_
- `float heading`  
  _protected_
- `HeadRotation headRotationComponent`
- `String[] itemArray`
- `ItemComponent itemComponent`
- `Vector3d itemPosition`
- `List<String> items`  
  _final_
- `ItemStack itemStack`
- `TransformComponent itemTransformComponent`
- `EntityPositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `Vector3d selfPosition`
- `TransformComponent selfTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `return true`
- `return true`
- `return true`
- `float viewCone`  
  _final_

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `new EntityPositionProvider()`
- **method** `boolean filterItem(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> itemRef, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `getAttitudes(support)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(itemRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getHasLineOfSight(support)`
- **ctor** `getItemAttitude(itemStack)`
- **ctor** `getItems(support)`
- **ctor** `getItemStack()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRange(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getViewSectorRadians(support)`
- **ctor** `getYaw()`
- **ctor** `if(droppedItem == null)`
- **ctor** `if(this.viewCone > 0.0F)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireDroppedItemDistance(this.range)`
- **method** `public SensorDroppedItem(@Nonnull BuilderSensorDroppedItem builder, @Nonnull BuilderSupport support)`

