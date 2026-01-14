# server/npc/blackboard/view/IBlackboardView.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/IBlackboardView.java`
- **Package:** `com.hypixel.hytale.server.npc.blackboard.view`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.component.Store`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.entities.NPCEntity`
- `javax.annotation.Nonnull`

## Types

### interface `IBlackboardView`

```java
public interface IBlackboardView extends IBlackboardView<View>>
```

#### Methods / Constructors

- **method** `void cleanup()`
- **method** `View getUpdatedView(@Nonnull Ref<EntityStore> paramRef, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void initialiseEntity(@Nonnull Ref<EntityStore> paramRef, @Nonnull NPCEntity paramNPCEntity)`
- **method** `boolean isOutdated(@Nonnull Ref<EntityStore> paramRef, @Nonnull Store<EntityStore> paramStore)`
- **method** `void onWorldRemoved()`

