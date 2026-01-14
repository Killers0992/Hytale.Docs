# server/core/command/commands/debug/server/ServerStatsCpuCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/server/ServerStatsCpuCommand.java`

## Types

### class `ServerStatsCpuCommand`

```java
public class ServerStatsCpuCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_SERVER_STATS_CPU_FULL_USAGE_INFO`  
  _final_
- `Message MESSAGE_COMMANDS_SERVER_STATS_CPU_USAGE_INFO`  
  _final_
- `Message MESSAGE_COMMANDS_SERVER_STATS_FULL_INFO_UNAVAILABLE`  
  _final_
- `OperatingSystemMXBean operatingSystemMXBean`
- `RuntimeMXBean runtimeMXBean`
- `OperatingSystemMXBean sunOSBean`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getOperatingSystemMXBean()`
- **ctor** `getRuntimeMXBean()`
- **ctor** `if(operatingSystemMXBean instanceof OperatingSystemMXBean)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SERVER_STATS_FULL_INFO_UNAVAILABLE)`
- **method** `public ServerStatsCpuCommand()`
- **ctor** `super("cpu", "server.commands.server.stats.cpu.desc")`
- **ctor** `translation("server.commands.server.stats.cpu.fullUsageInfo")`
- **ctor** `translation("server.commands.server.stats.fullInfoUnavailable")`
- **ctor** `translation("server.commands.server.stats.cpu.usageInfo")`

