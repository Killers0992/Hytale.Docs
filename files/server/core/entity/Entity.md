# server/core/entity/Entity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/Entity.java`

## Types

### class `Entity`

```java
abstract class Entity implements Component<EntityStore>
```

#### Fields

- `String animationId`
- `String animationId`
- `Archetype<EntityStore> archetype`
- `WorldChunk chunk`
- `DirectDecodeCodec<Entity> codec`
- `Entity> codec`
- `BuilderCodec<Entity> CODEC`  
  _final_
- `Component component`
- `Store<EntityStore> componentStore`
- `ComponentType componentType`
- `Entity> componentType`
- `Entity> constructor`
- `String DEATH`  
  _final_
- `String DESPAWN`  
  _final_
- `EntityRemoveEvent> dispatcher`
- `KeyedCodec<String> DISPLAY_NAME`  
  _final_
- `BsonDocument document`
- `Entity entity`
- `return false`
- `return false`
- `return false`
- `return false`
- `String FLY_SUFFIX`  
  _final_
- `Holder<EntityStore> holder`
- `return holder`
- `Holder<EntityStore> holder1`
- `return holder1`
- `String HURT`  
  _final_
- `int i`
- `String key`
- `String legacyDisplayName`  
  _protected_
- `UUID legacyUuid`  
  _protected_
- `HytaleLogger LOGGER`  
  _final_
- `KeyedCodec<Model.ModelReference> MODEL`  
  _final_
- `int networkId`  
  _protected_
- `Ref<EntityStore> reference`  
  _protected_
- `Throwable removedBy`  
  _protected_
- `int result`
- `return result`
- `Store<EntityStore> store`
- `String SWIM_SUFFIX`  
  _final_
- `Entity t`
- `return t`
- `TransformComponent transformComponent`  
  _private_
- `TransformComponent transformComponent`
- `return transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `int UNASSIGNED_ID`  
  _final_
- `KeyedCodec<UUID> UUID`  
  _final_
- `int VERSION`  
  _final_
- `AtomicBoolean wasRemoved`  
  _final_
- `World world`  
  _protected_

#### Methods / Constructors

- **ctor** `addComponent(componentType, component)`
- **ctor** `addComponent(componentType, this)`
- **ctor** `apply(null)`
- **ctor** `asDocument()`
- **ctor** `assign(locX, locY, locZ)`
- **method** `new AtomicBoolean()`
- **ctor** `build()`
- **ctor** `catch(Throwable t)`
- **method** `void clearReference()`  
  _public_
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `debugAssertInTickingThread()`
- **ctor** `dispatchFor(EntityRemoveEvent.class, key)`
- **method** `public Entity(@Nullable World world)`
- **method** `public Entity()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getAnimationId()`
- **ctor** `getArchetype(this.reference)`
- **ctor** `getChunk()`
- **ctor** `getComponent(this.reference, componentType)`
- **ctor** `getDeathAnimationId()`
- **method** `String[] getDeathAnimationIds(@Nonnull MovementStates movementStates, @Nonnull DamageCause damageCause)`  
  _static_
- **method** `String[] getHurtAnimationIds(@Nonnull MovementStates movementStates, @Nonnull DamageCause damageCause)`  
  _static_
- **method** `String getLegacyDisplayName()`  
  _public_
- **method** `int getNetworkId()`  
  _public_
- **method** `Ref<EntityStore> getReference()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `TransformComponent getTransformComponent()`  
  _public_
- **method** `UUID getUuid()`  
  _public_
- **method** `World getWorld()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.world == null || this.reference == null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(this instanceof Player)`
- **ctor** `if(codec == null)`
- **ctor** `if(movementStates.flying)`
- **ctor** `if(movementStates.flying)`
- **method** `new IllegalStateException("Called before entity was init")`
- **method** `boolean isCollidable()`  
  _public_
- **method** `boolean isHiddenFromLivingEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `join()`
- **ctor** `length()`
- **method** `void loadIntoWorld(@Nonnull World world)`  
  _public_
- **ctor** `log("getPositionComponent called async")`
- **method** `void markNeedsSave()`  
  _public_
- **ctor** `markNeedsSaving()`
- **method** `void moveTo(@Nonnull Ref<EntityStore> ref, double locX, double locY, double locZ, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `newHolder()`
- **ctor** `newHolder()`
- **method** `boolean remove()`  
  _public_
- **ctor** `removeEntity(this.reference, RemoveReason.REMOVE)`
- **ctor** `set(false)`
- **method** `void setLegacyUUID(@Nullable UUID uuid)`  
  _public_
- **method** `void setReference(@Nonnull Ref<EntityStore> reference)`  
  _public_
- **method** `void setTransformComponent(TransformComponent transform)`  
  _public_
- **ctor** `takeNextNetworkId()`
- **ctor** `this()`
- **method** `new Throwable()`
- **method** `Holder<EntityStore> toHolder()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `void unloadFromWorld()`  
  _public_
- **method** `boolean wasRemoved()`  
  _public_

### class `DefaultAnimations`

```java
static class DefaultAnimations
```

#### Fields

- `String animationId`
- `String animationId`
- `String DEATH`  
  _final_
- `String DESPAWN`  
  _final_
- `String FLY_SUFFIX`  
  _final_
- `String HURT`  
  _final_
- `String SWIM_SUFFIX`  
  _final_

#### Methods / Constructors

- **ctor** `getAnimationId()`
- **ctor** `getDeathAnimationId()`
- **method** `String[] getDeathAnimationIds(@Nonnull MovementStates movementStates, @Nonnull DamageCause damageCause)`  
  _static_
- **method** `String[] getHurtAnimationIds(@Nonnull MovementStates movementStates, @Nonnull DamageCause damageCause)`  
  _static_
- **ctor** `if(movementStates.flying)`
- **ctor** `if(movementStates.flying)`

