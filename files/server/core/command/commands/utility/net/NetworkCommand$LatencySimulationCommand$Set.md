# server/core/command/commands/utility/net/NetworkCommand$LatencySimulationCommand$Set.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/net/NetworkCommand$LatencySimulationCommand$Set.java`

## Types

### class `Set`

```java
class Set extends AbstractTargetPlayerCommand /* */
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

