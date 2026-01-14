# server/npc/blackboard/view/IBlackboardViewManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/IBlackboardViewManager.java`
- **Package:** `com.hypixel.hytale.server.npc.blackboard.view`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.blackboard.Blackboard`
- `java.util.function.Consumer`

## Types

### interface `IBlackboardViewManager`

```java
public interface IBlackboardViewManager extends IBlackboardView<View>>
```

#### Methods / Constructors

- **method** `void cleanup()`
- **method** `void clear()`
- **method** `void forEachView(Consumer<View> paramConsumer)`
- **method** `View get(Ref<EntityStore> paramRef, Blackboard paramBlackboard, ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `View get(Vector3d paramVector3d, Blackboard paramBlackboard)`
- **method** `View get(int paramInt1, int paramInt2, Blackboard paramBlackboard)`
- **method** `View get(long paramLong, Blackboard paramBlackboard)`
- **method** `View getIfExists(long paramLong)`
- **method** `void onWorldRemoved()`

