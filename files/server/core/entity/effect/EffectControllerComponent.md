# server/core/entity/effect/EffectControllerComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/effect/EffectControllerComponent.java`

## Types

### class `EffectControllerComponent`

```java
public class EffectControllerComponent implements Component<EntityStore>
```

#### Fields

- `ActiveEntityEffect activeEffectEntry`
- `Int2ObjectMap<ActiveEntityEffect> activeEffects`  
  _final_
- `ActiveEntityEffect activeEntityEffectEntry`
- `ActiveEntityEffect activeEntityEffectEntry`
- `ActiveEntityEffect[] activeEntityEffects`
- `ActiveEntityEffect[] activeEntityEffects`
- `return activeEntityEffects`
- `int activeModelChangeEntityEffectIndex`  
  _protected_
- `int[] cachedActiveEffectIndexes`  
  _protected_
- `EntityEffectUpdate[] changeArray`
- `return changeArray`
- `ObjectList<EntityEffectUpdate> changes`  
  _protected_
- `BuilderCodec<EffectControllerComponent> CODEC`  
  _final_
- `ActiveEntityEffect currentActiveEntityEffectEntry`
- `ActiveEntityEffect currentActiveEntityEffectEntry`
- `float duration`
- `int effect`
- `EntityEffect entityEffect`
- `ActiveEntityEffect entityEffect`
- `int entityEffectIndex`
- `int entityEffectIndex`
- `int entityEffectIndex`
- `Int2ObjectMap.Entry<ActiveEntityEffect> entry`
- `return false`
- `return false`
- `return false`
- `return false`
- `int index`
- `int index`
- `boolean infinite`
- `IntArraySet intArraySet`
- `IntIterator<Integer> intIterator`
- `boolean isInvulnerable`  
  _protected_
- `boolean isNetworkOutdated`  
  _protected_
- `ObjectIterator<Int2ObjectMap.Entry<ActiveEntityEffect>> iterator`
- `ModelAsset modelAsset`
- `ModelComponent modelComponent`
- `return null`
- `ObjectIterator<ActiveEntityEffect> objectIterator`
- `Model originalModel`  
  _protected_
- `OverlapBehavior overlapBehavior`
- `Entity ownerEntity`
- `Entity ownerEntity`
- `Entity ownerEntity`
- `LivingEntity ownerLivingEntity`
- `LivingEntity ownerLivingEntity`
- `LivingEntity ownerLivingEntity`
- `LivingEntity ownerLivingEntity`
- `PlayerSkinComponent playerSkinComponent`
- `Model scaledModel`
- `boolean temp`
- `return temp`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(update)`
- **ctor** `addActiveEntityEffects(activeEntityEffects)`
- **method** `void addActiveEntityEffects(@Nonnull ActiveEntityEffect[] activeEntityEffects)`  
  _public_
- **ctor** `addAll(effectControllerComponent.changes)`
- **method** `void addChange(@Nonnull EntityEffectUpdate update)`  
  _private_
- **method** `boolean addEffect(@Nonnull Ref<EntityStore> ownerRef, @Nonnull EntityEffect entityEffect, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return addEffect(ownerRef, entityEffectIndex, entityEffect, componentAccessor)`
- **method** `boolean addEffect(@Nonnull Ref<EntityStore> ownerRef, int entityEffectIndex, @Nonnull EntityEffect entityEffect, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return addEffect(ownerRef, entityEffectIndex, entityEffect, duration, overlapBehavior, componentAccessor)`
- **method** `boolean addEffect(@Nonnull Ref<EntityStore> ownerRef, @Nonnull EntityEffect entityEffect, float duration, @Nonnull OverlapBehavior overlapBehavior, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return addEffect(ownerRef, entityEffectIndex, entityEffect, duration, overlapBehavior, componentAccessor)`
- **method** `boolean addEffect(@Nonnull Ref<EntityStore> ownerRef, int entityEffectIndex, @Nonnull EntityEffect entityEffect, float duration, @Nonnull OverlapBehavior overlapBehavior, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return addInfiniteEffect(ownerRef, entityEffectIndex, entityEffect, componentAccessor)`
- **method** `boolean addInfiniteEffect(@Nonnull Ref<EntityStore> ownerRef, int entityEffectIndex, @Nonnull EntityEffect entityEffect, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `build()`
- **ctor** `clear()`
- **method** `void clearChanges()`  
  _public_
- **method** `void clearEffects(@Nonnull Ref<EntityStore> ownerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `EffectControllerComponent clone()`  
  _public_
- **method** `EntityEffectUpdate[] consumeChanges()`  
  _public_
- **method** `boolean consumeNetworkOutdated()`  
  _public_
- **method** `EntityEffectUpdate[] createInitUpdates()`  
  _public_
- **ctor** `createRandomScaleModel(modelAsset)`
- **method** `public EffectControllerComponent(@Nonnull EffectControllerComponent effectControllerComponent)`
- **method** `new EffectControllerComponent(this)`
- **method** `public EffectControllerComponent()`
- **ctor** `fastIterator(this.activeEffects)`
- **ctor** `for(ActiveEntityEffect activeEntityEffect : activeEntityEffects)`
- **ctor** `for(IntIterator<Integer> intIterator = intArraySet.iterator()`
- **ctor** `get(entityEffectIndex)`
- **ctor** `get(entityEffectIndex)`
- **ctor** `get(entityEffectIndex)`
- **method** `int[] getActiveEffectIndexes()`  
  _public_
- **method** `Int2ObjectMap<ActiveEntityEffect> getActiveEffects()`  
  _public_
- **ctor** `getAllActiveEntityEffects()`
- **method** `ActiveEntityEffect[] getAllActiveEntityEffects()`  
  _public_
- **ctor** `getAsset(entityEffectIndex)`
- **method** `EffectControllerComponent> getComponentType()`
- **ctor** `getDuration()`
- **ctor** `getEffectControllerComponentType()`
- **ctor** `getEntity(ownerRef, componentAccessor)`
- **ctor** `getEntity(ownerRef, componentAccessor)`
- **ctor** `getEntity(ownerRef, componentAccessor)`
- **ctor** `getEntity(ownerRef, componentAccessor)`
- **ctor** `getIndex(activeEntityEffect.entityEffectId)`
- **ctor** `getModel()`
- **ctor** `getOverlapBehavior()`
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(activeEntityEffects != null)`
- **ctor** `if(entityEffectIndex == Integer.MIN_VALUE)`
- **ctor** `if(infinite)`
- **ctor** `if(entityEffectIndex == Integer.MIN_VALUE)`
- **ctor** `if(currentActiveEntityEffectEntry != null)`
- **ctor** `if(ownerEntity instanceof LivingEntity)`
- **ctor** `if(currentActiveEntityEffectEntry == null)`
- **ctor** `if(ownerEntity instanceof LivingEntity)`
- **ctor** `if(this.originalModel != null && this.activeModelChangeEntityEffectIndex == activeEffectIndex)`
- **ctor** `if(playerSkinComponent != null)`
- **ctor** `if(entityEffectIndex != Integer.MIN_VALUE)`
- **ctor** `if(entityEffect == null)`
- **ctor** `if(activeEffectEntry == null)`
- **ctor** `if(ownerEntity instanceof LivingEntity)`
- **ctor** `if(ownerEntity instanceof LivingEntity)`
- **ctor** `if(this.originalModel != null)`
- **ctor** `if(this.cachedActiveEffectIndexes == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `intValue()`
- **ctor** `invalidateCache()`
- **ctor** `invalidateCache()`
- **ctor** `invalidateCache()`
- **ctor** `invalidateCache()`
- **ctor** `invalidateCache()`
- **method** `void invalidateCache()`  
  _public_
- **ctor** `isInfinite()`
- **method** `boolean isInvulnerable()`  
  _public_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **ctor** `put(entityEffectIndex, activeEntityEffectEntry)`
- **ctor** `put(entityEffectIndex, currentActiveEntityEffectEntry)`
- **ctor** `put(entityEffectIndex, activeEntityEffect)`
- **ctor** `remove(entityEffectIndex)`
- **method** `void removeEffect(@Nonnull Ref<EntityStore> ownerRef, int entityEffectIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void removeEffect(@Nonnull Ref<EntityStore> ownerRef, int entityEffectIndex, @Nonnull RemovalBehavior removalBehavior, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `removeEffect(ownerRef, effect, componentAccessor)`
- **method** `void setInvulnerable(boolean invulnerable)`  
  _public_
- **ctor** `setModelChange(ownerRef, entityEffect, entityEffectIndex, componentAccessor)`
- **ctor** `setModelChange(ownerRef, entityEffect, entityEffectIndex, componentAccessor)`
- **method** `void setModelChange(@Nonnull Ref<EntityStore> ownerRef, @Nonnull EntityEffect entityEffect, int entityEffectIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setNetworkOutdated()`
- **ctor** `setRecalculate(true)`
- **ctor** `setRecalculate(true)`
- **ctor** `setRecalculate(true)`
- **ctor** `setRecalculate(true)`
- **ctor** `switch(overlapBehavior)`
- **ctor** `switch(removalBehavior)`
- **ctor** `toArray(x$0 -> new EntityEffectUpdate[x$0])`
- **ctor** `toIntArray()`
- **method** `String toString()`  
  _public_
- **method** `void tryResetModelChange(@Nonnull Ref<EntityStore> ownerRef, int activeEffectIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_

