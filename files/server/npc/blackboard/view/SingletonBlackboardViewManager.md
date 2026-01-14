# server/npc/blackboard/view/SingletonBlackboardViewManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/SingletonBlackboardViewManager.java`

## Types

### class `SingletonBlackboardViewManager`

```java
public class SingletonBlackboardViewManager extends IBlackboardView<View>> /* */ implements IBlackboardViewManager<View> /* */ implements IBlackboardViewManager<View> /* */
```

#### Fields

- `View view`  
  _final_

#### Methods / Constructors

- **ctor** `accept(this.view)`
- **method** `void cleanup()`  
  _public_
- **ctor** `cleanup()`
- **method** `void clear()`  
  _public_
- **method** `void forEachView(@Nonnull Consumer<View> consumer)`  
  _public_
- **method** `View get(Ref<EntityStore> ref, Blackboard blackboard, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `View get(Vector3d position, Blackboard blackboard)`  
  _public_
- **method** `View get(int chunkX, int chunkZ, Blackboard blackboard)`  
  _public_
- **method** `View get(long index, Blackboard blackboard)`  
  _public_
- **method** `View getIfExists(long index)`  
  _public_
- **method** `void onWorldRemoved()`  
  _public_
- **ctor** `onWorldRemoved()`
- **method** `public SingletonBlackboardViewManager(View view)`

