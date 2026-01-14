# server/core/modules/collision/EntityCollisionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/EntityCollisionProvider.java`

## Types

### class `EntityCollisionProvider`

```java
public class EntityCollisionProvider
```

#### Fields

- `int ALLOC_SIZE`  
  _final_
- `Archetype<EntityStore> archetype`
- `Box boundingBox`  
  _protected_
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `Vector3d collisionPosition`  
  _final_
- `EntityContactData[] contacts`  
  _protected_
- `int count`  
  _protected_
- `Vector3d direction`  
  _protected_
- `Entity entity`
- `ComponentAccessor<EntityStore>> entityFilter`
- `EntityStore> entitySpatialResource`
- `double EXTRA_DISTANCE`  
  _final_
- `return false`
- `return false`
- `return false`
- `int i`
- `int i`
- `Ref<EntityStore> ignoreOther`  
  _protected_
- `Ref<EntityStore> ignoreSelf`  
  _protected_
- `boolean isDead`
- `boolean isProjectile`
- `Vector2d minMax`  
  _final_
- `double nearestCollisionStart`  
  _protected_
- `ObjectListIterator<Ref<EntityStore>> objectListIterator1`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator2`
- `EntityStore> playerSpatialResource`
- `Vector3d position`  
  _protected_
- `Vector3d position`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `ObjectList<Ref<EntityStore>> results`
- `EntityContactData[] sortBuffer`  
  _protected_
- `Box tempBox`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `accept(ref, this)`
- **ctor** `accept(ref, this)`
- **method** `void acceptNearestIgnore(@Nonnull Ref<EntityStore> ref, @Nonnull EntityCollisionProvider collisionProvider, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `addScaled(this.direction, this.minMax.x)`
- **method** `new Box()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearRefs()`
- **method** `void clearRefs()`  
  _protected_
- **method** `double computeNearest(@Nonnull Box entityBoundingBox, @Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nullable Ref<EntityStore> ignoreSelf, @Nullable Ref<EntityStore> ignore, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `double computeNearest(@Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nonnull Box boundingBox, double radius, @Nonnull BiPredicate<Ref<EntityStore>, ComponentAccessor<EntityStore>> entityFilter, @Nullable Ref<EntityStore> ignoreSelf, @Nullable Ref<EntityStore> ignoreOther, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean defaultEntityFilter(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `public EntityCollisionProvider()`
- **method** `new EntityContactData()`
- **ctor** `for(int i = 0; i < this.contacts.length; i++)`
- **ctor** `for(int i = 0; i < this.count; i++)`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator1 = results.iterator()`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator2 = results.iterator()`
- **ctor** `getArchetype(ref)`
- **ctor** `getBoundingBox()`
- **method** `EntityContactData getContact(int index)`  
  _public_
- **method** `int getCount()`  
  _public_
- **ctor** `getEntity(ref, componentAccessor)`
- **ctor** `getPosition()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(isDead)`
- **ctor** `if(collisionProvider.minMax.x < collisionProvider.nearestCollisionStart)`
- **method** `boolean isColliding(@Nonnull Ref<EntityStore> ref, @Nonnull Vector2d minMax, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `isValid()`
- **method** `void iterateEntitiesInSphere(@Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nonnull Box boundingBox, double radius, @Nonnull BiConsumer<Ref<EntityStore>, EntityCollisionProvider> consumer, @Nonnull BiConsumer<Ref<EntityStore>, EntityCollisionProvider> consumerPlayer, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `next()`
- **ctor** `next()`
- **method** `void setContact(@Nonnull Entity entity)`  
  _protected_
- **ctor** `setContact(entity)`
- **method** `new Vector2d()`
- **method** `new Vector3d()`

