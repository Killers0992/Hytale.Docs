# server/core/modules/accesscontrol/ban/Ban.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/ban/Ban.java`
- **Package:** `com.hypixel.hytale.server.core.modules.accesscontrol.ban`

## Imports

- `com.google.gson.JsonObject`
- `com.hypixel.hytale.server.core.modules.accesscontrol.provider.AccessProvider`
- `java.time.Instant`
- `java.util.Optional`
- `java.util.UUID`

## Types

### interface `Ban`

```java
public interface Ban extends AccessProvider
```

#### Methods / Constructors

- **method** `UUID getBy()`
- **method** `Optional<String> getReason()`
- **method** `UUID getTarget()`
- **method** `Instant getTimestamp()`
- **method** `String getType()`
- **method** `boolean isInEffect()`
- **method** `JsonObject toJsonObject()`

