# server/core/entity/entities/player/windows/Window.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/windows/Window.java`

## Types

### class `Window`

```java
abstract class Window
```

#### Fields

- `Window>> CLIENT_REQUESTABLE_WINDOW_TYPES`
- `WindowCloseEvent> closeEventRegistry`
- `return false`
- `return false`
- `return false`
- `int id`  
  _private_
- `AtomicBoolean isDirty`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `WindowManager manager`  
  _private_
- `AtomicBoolean needRebuild`  
  _final_
- `PlayerRef playerRef`  
  _private_
- `int result`
- `return result`
- `return true`
- `Window window`
- `WindowType windowType`  
  _final_

#### Methods / Constructors

- **ctor** `addProperty("needRebuild", Boolean.TRUE)`
- **method** `new AtomicBoolean()`
- **method** `new AtomicBoolean()`
- **method** `void close()`  
  _public_
- **ctor** `closeWindow(this.id)`
- **method** `boolean consumeIsDirty()`  
  _protected_
- **method** `void consumeNeedRebuild()`  
  _protected_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.playerRef, window.playerRef)`
- **ctor** `forEnclosingClass()`
- **ctor** `getAndSet(false)`
- **method** `JsonObject getData()`  
  _abstract_
- **method** `int getId()`  
  _public_
- **method** `PlayerRef getPlayerRef()`  
  _public_
- **method** `WindowType getType()`  
  _public_
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `void init(@Nonnull PlayerRef playerRef, @Nonnull WindowManager manager)`  
  _public_
- **method** `void invalidate()`  
  _protected_
- **method** `void onClose()`  
  _protected_
- **method** `void onClose0()`  
  _abstract_
- **ctor** `onClose0()`
- **method** `boolean onOpen()`  
  _protected_
- **method** `boolean onOpen0()`  
  _abstract_
- **method** `return onOpen0()`
- **ctor** `register(priority, null, consumer)`
- **method** `EventRegistration registerCloseEvent(@Nonnull Consumer<WindowCloseEvent> consumer)`  
  _public_
- **method** `EventRegistration registerCloseEvent(short priority, @Nonnull Consumer<WindowCloseEvent> consumer)`  
  _public_
- **method** `EventRegistration registerCloseEvent(@Nonnull EventPriority priority, @Nonnull Consumer<WindowCloseEvent> consumer)`  
  _public_
- **ctor** `remove("needRebuild")`
- **ctor** `set(true)`
- **ctor** `set(true)`
- **ctor** `set(false)`
- **method** `void setId(int id)`  
  _public_
- **method** `void setNeedRebuild()`  
  _protected_
- **method** `new SyncEventBusRegistry(LOGGER, WindowCloseEvent.class)`
- **method** `public Window(@Nonnull WindowType windowType)`

### class `WindowCloseEvent`

```java
static class WindowCloseEvent implements IEvent<Void>
```

