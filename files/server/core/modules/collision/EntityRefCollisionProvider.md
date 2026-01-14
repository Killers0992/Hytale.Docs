# server/core/modules/collision/EntityRefCollisionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/EntityRefCollisionProvider.java`

## Types

### class `EntityRefCollisionProvider`

```java
public class EntityRefCollisionProvider
```

#### Fields

- `int ALLOC_SIZE`  
  _final_
- `Archetype<EntityStore> archetype`
- `Box boundingBox`  
  _protected_
- `BoundingBox boundingBoxComponent`
- `Vector3d collisionPosition`  
  _final_
- `EntityContactData[] contacts`  
  _protected_
- `int count`  
  _protected_
- `Vector3d direction`  
  _protected_
- `Box entityBoundingBox`
- `CommandBuffer<EntityStore>> entityFilter`
- `double EXTRA_DISTANCE`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String hitDetail`  
  _protected_
- `int i`
- `int i`
- `Ref<EntityStore> ignoreOther`  
  _protected_
- `Ref<EntityStore> ignoreSelf`  
  _protected_
- `Entity legacy`
- `Vector2d minMax`  
  _final_
- `double nearestCollisionStart`  
  _protected_
- `Vector3d position`  
  _protected_
- `EntityContactData[] sortBuffer`  
  _protected_
- `EntityStore> spatial`
- `Box tempBox`  
  _final_
- `List<Ref<EntityStore>> tmpResults`  
  _protected_
- `Vector3d tmpVector`  
  _protected_
- `TransformComponent transformComponent`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `accept(this, result, commandBuffer)`
- **method** `void acceptNearestIgnore(@Nonnull Ref<EntityStore> entity, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _protected_
- **ctor** `addScaled(this.direction, this.minMax.x)`
- **ctor** `assign(this.collisionPosition, this.minMax.x, this.minMax.y, ref, detailName)`
- **method** `new Box()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearRefs()`
- **method** `void clearRefs()`  
  _protected_
- **ctor** `collect(pos, radius, this.tmpResults)`
- **method** `double computeNearest(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Box entityBoundingBox, @Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nullable Ref<EntityStore> ignoreSelf, @Nullable Ref<EntityStore> ignore)`  
  _public_
- **method** `double computeNearest(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nonnull Box boundingBox, double radius, @Nonnull BiPredicate<Ref<EntityStore>, CommandBuffer<EntityStore>> entityFilter, @Nullable Ref<EntityStore> ignoreSelf, @Nullable Ref<EntityStore> ignoreOther)`  
  _public_
- **method** `boolean defaultEntityFilter(@Nonnull Ref<EntityStore> entity, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **method** `new EntityContactData()`
- **method** `public EntityRefCollisionProvider()`
- **ctor** `for(int i = 0; i < this.contacts.length; i++)`
- **ctor** `for(int i = 0; i < this.count; i++)`
- **ctor** `for(Ref<EntityStore> result : this.tmpResults)`
- **ctor** `getArchetype(entity)`
- **ctor** `getBoundingBox()`
- **method** `EntityContactData getContact(int i)`  
  _public_
- **method** `int getCount()`  
  _public_
- **ctor** `getKey()`
- **method** `boolean isColliding(@Nonnull Ref<EntityStore> ref, @Nonnull Vector2d minMax, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _protected_
- **ctor** `iterateEntitiesInSphere(commandBuffer, pos, dir, boundingBox, radius, EntityRefCollisionProvider::acceptNearestIgnore)`
- **method** `void iterateEntitiesInSphere(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nonnull Box boundingBox, double radius, @Nonnull TriConsumer<EntityRefCollisionProvider, Ref<EntityStore>, CommandBuffer<EntityStore>> consumer)`  
  _protected_
- **method** `new ObjectArrayList()`
- **method** `void setContact(@Nonnull Ref<EntityStore> ref, @Nonnull String detailName)`  
  _protected_
- **ctor** `setContact(entity, this.hitDetail)`
- **method** `new Vector2d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

