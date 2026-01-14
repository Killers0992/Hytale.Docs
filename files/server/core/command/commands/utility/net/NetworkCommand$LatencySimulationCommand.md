# server/core/command/commands/utility/net/NetworkCommand$LatencySimulationCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/net/NetworkCommand$LatencySimulationCommand.java`

## Types

### class `LatencySimulationCommand`

```java
public class LatencySimulationCommand extends AbstractCommandCollection /* */
```

#### Fields

- `Channel channel`
- `Channel channel`
- `int delay`
- `RequiredArg<Integer> delayArg`  
  _final_
- `Message MESSAGE_COMMANDS_LATENCY_SIMULATION_RESET_SUCCESS`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "latsim" })`
- **ctor** `addAliases(new String[] { "clear" })`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChannel()`
- **ctor** `getChannel()`
- **ctor** `intValue()`
- **method** `public LatencySimulationCommand()`
- **ctor** `Reset()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_LATENCY_SIMULATION_RESET_SUCCESS)`
- **ctor** `Set()`
- **ctor** `setLatency(channel, delay, TimeUnit.MILLISECONDS)`
- **ctor** `setLatency(channel, 0L, TimeUnit.MILLISECONDS)`
- **ctor** `super("latencysimulation", "server.commands.latencySimulation.desc")`
- **ctor** `super("set", "server.commands.latencySimulation.set.desc")`
- **ctor** `super("reset", "server.commands.latencySimulation.reset.desc")`
- **ctor** `translation("server.commands.latencySimulation.reset.success")`

### class `Set`

```java
static class Set extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Channel channel`
- `int delay`
- `RequiredArg<Integer> delayArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChannel()`
- **ctor** `intValue()`
- **ctor** `Set()`
- **ctor** `setLatency(channel, delay, TimeUnit.MILLISECONDS)`
- **ctor** `super("set", "server.commands.latencySimulation.set.desc")`

### class `Reset`

```java
static class Reset extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Channel channel`
- `Message MESSAGE_COMMANDS_LATENCY_SIMULATION_RESET_SUCCESS`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "clear" })`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChannel()`
- **ctor** `Reset()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_LATENCY_SIMULATION_RESET_SUCCESS)`
- **ctor** `setLatency(channel, 0L, TimeUnit.MILLISECONDS)`
- **ctor** `super("reset", "server.commands.latencySimulation.reset.desc")`
- **ctor** `translation("server.commands.latencySimulation.reset.success")`

