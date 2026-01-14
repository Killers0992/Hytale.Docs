# server/npc/blackboard/Blackboard.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/Blackboard.java`

## Types

### class `Blackboard`

```java
public class Blackboard implements Resource<EntityStore> /* */
```

#### Fields

- `Blackboard blackboard`
- `return blackboard`
- `BlockEventView blockEventView`
- `BlockEventView blockEventView`
- `Iterator<IBlackboardViewManager> iterator`
- `Iterator<IBlackboardViewManager> iterator`
- `HytaleLogger LOGGER`  
  _final_
- `IBlackboardViewManager<?> manager`
- `IBlackboardViewManager<?> manager`
- `IBlackboardViewManager<?>> views`

#### Methods / Constructors

- **method** `new Blackboard()`
- **method** `void cleanupViews()`  
  _public_
- **method** `void clear()`  
  _public_
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `forEachView(view -> { /* */ if (view instanceof BlockEventView)`
- **ctor** `forEachView(view -> { /* */ if (view instanceof BlockEventView)`
- **method** `void forEachView(Class<View> viewTypeClass, Consumer<View> consumer)`
- **ctor** `forEachView(consumer)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(ref, this, componentAccessor)`
- **ctor** `get(chunkX, chunkZ, this)`
- **ctor** `get(index, this)`
- **ctor** `getBlackboardResourceType()`
- **method** `View getIfExists(Class<View> viewTypeClass, long index)`
- **ctor** `getIfExists(index)`
- **method** `Blackboard> getResourceType()`
- **method** `View getView(Class<View> viewTypeClass, Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`
- **method** `View getView(Class<View> viewTypeClass, int chunkX, int chunkZ)`
- **method** `View getView(Class<View> viewTypeClass, long index)`
- **method** `IBlackboardViewManager<View> getViewManager(Class<View> viewTypeClass)`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `void init(@Nonnull World world)`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `void onEntityBreakBlock(@Nonnull Ref<EntityStore> ref, @Nonnull BreakBlockEvent event)`  
  _public_
- **ctor** `onEntityBreakBlock(ref, event)`
- **method** `void onEntityDamageBlock(@Nonnull Ref<EntityStore> ref, @Nonnull DamageBlockEvent event)`  
  _public_
- **ctor** `onEntityDamageBlock(ref, event)`
- **method** `void onWorldRemoved()`  
  _public_
- **ctor** `put(clazz, holder)`
- **ctor** `putAll(this.views)`
- **method** `void registerViewType(@Nonnull Class<View> clazz, @Nonnull IBlackboardViewManager<View> holder)`

