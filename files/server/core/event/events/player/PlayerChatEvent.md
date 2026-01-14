# server/core/event/events/player/PlayerChatEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerChatEvent.java`

## Types

### class `PlayerChatEvent`

```java
public class PlayerChatEvent implements IAsyncEvent<String>, ICancellable
```

#### Fields

- `boolean cancelled`  
  _private_
- `String content`  
  _private_
- `Formatter DEFAULT_FORMATTER`  
  _final_
- `Formatter formatter`  
  _private_
- `PlayerRef sender`  
  _private_
- `List<PlayerRef> targets`  
  _private_

#### Methods / Constructors

- **method** `Message format(@Nonnull PlayerRef param1PlayerRef, @Nonnull String param1String)`
- **method** `String getContent()`  
  _public_
- **method** `Formatter getFormatter()`  
  _public_
- **method** `PlayerRef getSender()`  
  _public_
- **method** `List<PlayerRef> getTargets()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **method** `public PlayerChatEvent(@Nonnull PlayerRef sender, @Nonnull List<PlayerRef> targets, @Nonnull String content)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **method** `void setContent(@Nonnull String content)`  
  _public_
- **method** `void setFormatter(@Nonnull Formatter formatter)`  
  _public_
- **method** `void setSender(@Nonnull PlayerRef sender)`  
  _public_
- **method** `void setTargets(@Nonnull List<PlayerRef> targets)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### interface `Formatter`

```java
static interface Formatter
```

#### Methods / Constructors

- **method** `Message format(@Nonnull PlayerRef param1PlayerRef, @Nonnull String param1String)`

