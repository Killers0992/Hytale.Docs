# server/core/entity/entities/player/pages/CustomUIPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/CustomUIPage.java`

## Types

### class `CustomUIPage`

```java
abstract class CustomUIPage
```

#### Fields

- `UICommandBuilder commandBuilder`
- `UIEventBuilder eventBuilder`
- `CustomPageLifetime lifetime`  
  _protected_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`

#### Methods / Constructors

- **method** `void build(@Nonnull Ref<EntityStore> paramRef, @Nonnull UICommandBuilder paramUICommandBuilder, @Nonnull UIEventBuilder paramUIEventBuilder, @Nonnull Store<EntityStore> paramStore)`  
  _abstract_
- **method** `void close()`  
  _protected_
- **method** `public CustomUIPage(@Nonnull PlayerRef playerRef, @Nonnull CustomPageLifetime lifetime)`
- **method** `CustomPageLifetime getLifetime()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `void handleDataEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, String rawData)`  
  _public_
- **method** `void onDismiss(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void rebuild()`  
  _protected_
- **method** `void sendUpdate()`  
  _protected_
- **ctor** `sendUpdate(null, false)`
- **method** `void sendUpdate(@Nullable UICommandBuilder commandBuilder)`  
  _protected_
- **ctor** `sendUpdate(commandBuilder, false)`
- **method** `void sendUpdate(@Nullable UICommandBuilder commandBuilder, boolean clear)`  
  _protected_
- **method** `void setLifetime(@Nonnull CustomPageLifetime lifetime)`  
  _public_
- **ctor** `setPage(ref, store, Page.None)`
- **method** `new UICommandBuilder()`
- **method** `new UIEventBuilder()`

