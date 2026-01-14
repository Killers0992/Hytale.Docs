# server/npc/corecomponents/items/ActionDropItem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/items/ActionDropItem.java`

## Types

### class `ActionDropItem`

```java
public class ActionDropItem extends ActionWithDelay
```

#### Fields

- `Vector3d direction`
- `double[] distance`
- `ItemStack drop`
- `Vector3d dropDirection`  
  _final_
- `String dropList`  
  _final_
- `double[] dropSector`
- `float dropSectorEnd`  
  _final_
- `float dropSectorStart`  
  _final_
- `float end`
- `float eyeHeight`
- `float heading`
- `HeadRotation headRotationComponent`
- `float height`
- `boolean highPitch`  
  _final_
- `String item`  
  _final_
- `ItemModule itemModule`
- `double maxDistance`  
  _final_
- `double minDistance`  
  _final_
- `ModelComponent modelComponent`
- `float[] pitch`  
  _final_
- `List<ItemStack> randomItemsToDrop`
- `float throwSpeed`  
  _protected_
- `TransformComponent transformComponent`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionDropItem(@Nonnull BuilderActionDropItem builder, @Nonnull BuilderSupport support)`
- **ctor** `assign(direction)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `createItem(this.item)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `for(ItemStack randomItem : randomItemsToDrop)`
- **ctor** `get()`
- **ctor** `getDirection()`
- **ctor** `getDistance()`
- **ctor** `getDropList(support)`
- **ctor** `getDropSectorRadians()`
- **ctor** `getItem(support)`
- **ctor** `getRandomItemDrops(this.dropList)`
- **ctor** `getThrowSpeed()`
- **ctor** `headingFromDirection(this.dropDirection.x, this.dropDirection.z)`
- **ctor** `if(this.item == null)`
- **ctor** `if(drop != null)`
- **ctor** `if(headRotationComponent != null)`
- **ctor** `isHighPitch()`
- **method** `void newDirection(@Nonnull Ref<EntityStore> ref, double distance, double height, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `normalize()`
- **method** `double pickDistance()`  
  _protected_
- **ctor** `prepareDelay()`
- **ctor** `randomRange(this.minDistance, this.maxDistance)`
- **ctor** `toVector3d()`
- **method** `new Vector3d()`

