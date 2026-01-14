# server/core/command/system/CommandSender.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/CommandSender.java`
- **Package:** `com.hypixel.hytale.server.core.command.system`

## Imports

- `com.hypixel.hytale.server.core.permissions.PermissionHolder`
- `com.hypixel.hytale.server.core.receiver.IMessageReceiver`
- `java.util.UUID`

## Types

### interface `CommandSender`

```java
public interface CommandSender extends IMessageReceiver, PermissionHolder
```

#### Methods / Constructors

- **method** `String getDisplayName()`
- **method** `UUID getUuid()`

