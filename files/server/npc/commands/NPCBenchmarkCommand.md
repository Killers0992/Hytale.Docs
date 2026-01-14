# server/npc/commands/NPCBenchmarkCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBenchmarkCommand.java`

## Types

### class `NPCBenchmarkCommand`

```java
public class NPCBenchmarkCommand extends CommandBase /* */
```

#### Fields

- `SensorSupportBenchmark bm`
- `SensorSupportBenchmark data`
- `Formatter formatter`
- `Formatter formatter`
- `int i`
- `int i`
- `Message MESSAGE_COMMANDS_NPC_BENCHMARK_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_NPC_BENCHMARK_START_FAILED`  
  _final_
- `TimeDistributionRecorder recorder`
- `int role`
- `int role`
- `int role`
- `FlagArg roleArg`  
  _final_
- `StringBuilder sb`
- `StringBuilder sb`
- `double seconds`
- `OptionalArg<Double> secondsArg`  
  _final_
- `FlagArg sensorSupportArg`  
  _final_
- `IntArrayList sortedIndices`
- `IntArrayList sortedIndices`
- `boolean success`

#### Methods / Constructors

- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append("PositionCache Update Times\n")`
- **ctor** `append('\n')`
- **ctor** `append("PositionCache Line of sight\n")`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(int i = 0; i < sortedIndices.size()`
- **ctor** `for(i = 0; i < sortedIndices.size()`
- **ctor** `for(i = 0; i < sortedIndices.size()`
- **ctor** `formatHeader(formatter)`
- **ctor** `formatHeaderLoS(formatter)`
- **ctor** `formatHeaderUpdateTimes(formatter)`
- **method** `new Formatter(sb)`
- **method** `new Formatter(sb)`
- **ctor** `formatValues(formatter, 10000L)`
- **ctor** `formatValuesUpdateTimeEntity(formatter)`
- **ctor** `formatValuesUpdateTimePlayer(formatter)`
- **ctor** `get(-1)`
- **ctor** `get(-1)`
- **ctor** `get(role)`
- **ctor** `getInt(i)`
- **ctor** `getInt(i)`
- **ctor** `getInt(i)`
- **ctor** `if(success)`
- **method** `void logRoleDistribution(@Nonnull TimeDistributionRecorder rec, @Nonnull StringBuilder sb, @Nonnull Formatter formatter, @Nonnull String name)`  
  _static_
- **method** `void logSensorSupportLoS(@Nonnull SensorSupportBenchmark bm, @Nonnull StringBuilder sb, @Nonnull Formatter formatter, @Nonnull String name)`  
  _static_
- **method** `void logSensorSupportUpdateTime(@Nonnull SensorSupportBenchmark bm, @Nonnull StringBuilder sb, @Nonnull Formatter formatter, @Nonnull String name)`  
  _static_
- **method** `public NPCBenchmarkCommand()`
- **ctor** `rem(-1)`
- **ctor** `rem(-1)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_BENCHMARK_DONE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_BENCHMARK_DONE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_BENCHMARK_START_FAILED)`
- **ctor** `super("benchmark", "server.commands.npc.benchmark.desc")`
- **ctor** `translation("server.commands.npc.benchmark.startFailed")`
- **ctor** `translation("server.commands.npc.benchmark.done")`
- **ctor** `withFlagArg("roles", "server.commands.npc.benchmark.role.desc")`
- **ctor** `withFlagArg("sensorsupport", "server.commands.npc.benchmark.sensor.desc")`

