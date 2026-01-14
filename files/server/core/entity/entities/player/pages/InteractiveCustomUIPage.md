# server/core/entity/entities/player/pages/InteractiveCustomUIPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/InteractiveCustomUIPage.java`

## Types

### class `InteractiveCustomUIPage`

```java
abstract class InteractiveCustomUIPage extends CustomUIPage /* */
```

#### Fields

- `T data`
- `BuilderCodec<T> eventDataCodec`  
  _final_
- `ExtraInfo extraInfo`
- `HytaleLogger LOGGER`  
  _final_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **ctor** `catch(IOException e)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `void handleDataEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull T data)`  
  _public_
- **method** `void handleDataEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, String rawData)`  
  _public_
- **ctor** `handleDataEvent(ref, store, data)`
- **method** `public InteractiveCustomUIPage(@Nonnull PlayerRef playerRef, @Nonnull CustomPageLifetime lifetime, @Nonnull BuilderCodec<T> eventDataCodec)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `new RuntimeException(e)`
- **method** `void sendUpdate(@Nullable UICommandBuilder commandBuilder, @Nullable UIEventBuilder eventBuilder, boolean clear)`  
  _protected_
- **method** `void sendUpdate(@Nullable UICommandBuilder commandBuilder, boolean clear)`  
  _protected_
- **ctor** `super(playerRef, lifetime)`

