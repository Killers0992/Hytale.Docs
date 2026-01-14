# server/core/modules/accesscontrol/ban/AbstractBan.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/ban/AbstractBan.java`

## Types

### class `AbstractBan`

```java
abstract class AbstractBan implements Ban /* */
```

#### Fields

- `UUID by`  
  _final_
- `JsonObject object`
- `return object`
- `Optional<String> reason`  
  _final_
- `UUID target`  
  _final_
- `Instant timestamp`  
  _final_

#### Methods / Constructors

- **method** `public AbstractBan(UUID target, UUID by, Instant timestamp, String reason)`
- **method** `UUID getBy()`  
  _public_
- **method** `Optional<String> getReason()`  
  _public_
- **method** `UUID getTarget()`  
  _public_
- **method** `Instant getTimestamp()`  
  _public_
- **method** `new JsonObject()`
- **ctor** `ofNullable(reason)`
- **method** `JsonObject toJsonObject()`  
  _public_

