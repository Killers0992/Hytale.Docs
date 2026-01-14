# server/core/modules/interaction/system/InteractionSystems$PlayerAddManagerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/system/InteractionSystems$PlayerAddManagerSystem.java`

## Types

### class `PlayerAddManagerSystem`

```java
public class PlayerAddManagerSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

