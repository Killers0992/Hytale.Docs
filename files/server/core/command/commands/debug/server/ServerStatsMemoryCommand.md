# server/core/command/commands/debug/server/ServerStatsMemoryCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/server/ServerStatsMemoryCommand.java`

## Types

### class `ServerStatsMemoryCommand`

```java
public class ServerStatsMemoryCommand extends CommandBase /* */
```

#### Fields

- `MemoryMXBean memoryMXBean`
- `Message MESSAGE_COMMANDS_SERVER_STATS_FULL_INFO_UNAVAILABLE`  
  _final_
- `Message MESSAGE_COMMANDS_SERVER_STATS_MEMORY_FULL_USAGE_INFO`  
  _final_
- `Message MESSAGE_COMMANDS_SERVER_STATS_MEMORY_USAGE_INFO`  
  _final_
- `OperatingSystemMXBean operatingSystemMXBean`
- `OperatingSystemMXBean sunOSBean`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "mem" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `Message formatMemoryUsage(@Nonnull MemoryUsage memoryUsage)`  
  _static_
- **ctor** `getMemoryMXBean()`
- **ctor** `getOperatingSystemMXBean()`
- **ctor** `if(operatingSystemMXBean instanceof OperatingSystemMXBean)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SERVER_STATS_FULL_INFO_UNAVAILABLE)`
- **method** `public ServerStatsMemoryCommand()`
- **ctor** `super("memory", "server.commands.server.stats.memory.desc")`
- **ctor** `translation("server.commands.server.stats.memory.fullUsageInfo")`
- **ctor** `translation("server.commands.server.stats.fullInfoUnavailable")`
- **ctor** `translation("server.commands.server.stats.memory.usageInfo")`

