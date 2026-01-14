# server/core/command/commands/utility/net/NetworkCommand$LatencySimulationCommand$Reset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/net/NetworkCommand$LatencySimulationCommand$Reset.java`

## Types

### class `Reset`

```java
class Reset extends AbstractTargetPlayerCommand /* */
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

