# server/core/modules/accesscontrol/provider/AccessProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/provider/AccessProvider.java`
- **Package:** `com.hypixel.hytale.server.core.modules.accesscontrol.provider`

## Imports

- `java.util.concurrent.CompletableFuture`
- `java.util.Optional`
- `java.util.UUID`
- `javax.annotation.Nonnull`

## Types

### interface `AccessProvider`

```java
public interface AccessProvider
```

#### Methods / Constructors

- **method** `CompletableFuture<Optional<String>> getDisconnectReason(UUID paramUUID)`

