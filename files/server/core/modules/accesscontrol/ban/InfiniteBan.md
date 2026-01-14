# server/core/modules/accesscontrol/ban/InfiniteBan.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/ban/InfiniteBan.java`

## Types

### class `InfiniteBan`

```java
public class InfiniteBan extends AbstractBan /* */
```

#### Fields

- `UUID by`
- `StringBuilder message`
- `String reason`
- `UUID target`
- `Instant timestamp`
- `return true`

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **method** `InfiniteBan fromJsonObject(@Nonnull JsonObject object)`  
  _static_
- **ctor** `getAsString()`
- **method** `CompletableFuture<Optional<String>> getDisconnectReason(UUID uuid)`  
  _public_
- **method** `String getType()`  
  _public_
- **method** `new InfiniteBan(target, by, timestamp, reason)`
- **method** `public InfiniteBan(UUID target, UUID by, Instant timestamp, String reason)`
- **method** `boolean isInEffect()`  
  _public_
- **method** `new JsonParseException(throwable)`
- **method** `new StringBuilder("You are permanently banned!")`
- **ctor** `super(target, by, timestamp, reason)`

