# server/core/modules/accesscontrol/ban/TimedBan.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/ban/TimedBan.java`

## Types

### class `TimedBan`

```java
public class TimedBan extends AbstractBan /* */
```

#### Fields

- `UUID by`
- `Instant expiresOn`  
  _final_
- `Instant expiresOn`
- `StringBuilder message`
- `JsonObject object`
- `return object`
- `String reason`
- `UUID target`
- `Duration timeRemaining`
- `Instant timestamp`

#### Methods / Constructors

- **ctor** `append('!')`
- **ctor** `catch(Throwable throwable)`
- **method** `TimedBan fromJsonObject(@Nonnull JsonObject object)`  
  _static_
- **ctor** `getAsString()`
- **method** `CompletableFuture<Optional<String>> getDisconnectReason(UUID uuid)`  
  _public_
- **method** `Instant getExpiresOn()`  
  _public_
- **method** `String getType()`  
  _public_
- **method** `boolean isInEffect()`  
  _public_
- **method** `new JsonParseException(throwable)`
- **ctor** `super(target, by, timestamp, reason)`
- **method** `new TimedBan(target, by, timestamp, expiresOn, reason)`
- **method** `public TimedBan(UUID target, UUID by, Instant timestamp, Instant expiresOn, String reason)`
- **method** `JsonObject toJsonObject()`  
  _public_
- **ctor** `toJsonObject()`

