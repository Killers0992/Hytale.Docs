# server/core/prefab/selection/SelectionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/SelectionProvider.java`
- **Package:** `com.hypixel.hytale.server.core.prefab.selection`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.server.core.entity.entities.Player`
- `com.hypixel.hytale.server.core.prefab.selection.standard.BlockSelection`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.sneakythrow.consumer.ThrowableConsumer`
- `javax.annotation.Nonnull`

## Types

### interface `SelectionProvider`

```java
public interface SelectionProvider
```

#### Methods / Constructors

- **method** `void computeSelectionCopy(@Nonnull Ref<EntityStore> paramRef, @Nonnull Player paramPlayer, @Nonnull ThrowableConsumer<BlockSelection, T> paramThrowableConsumer, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`

