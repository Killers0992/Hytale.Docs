# server/core/command/commands/debug/PingCommand$Clear.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/PingCommand$Clear.java`

## Types

### class `Clear`

```java
class Clear extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_PING_HISTORY_CLEARED`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "reset" })`
- **ctor** `clear()`
- **method** `public Clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_PING_HISTORY_CLEARED)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `super("clear", "server.commands.ping.clear.desc")`
- **ctor** `translation("server.commands.ping.historyCleared")`

