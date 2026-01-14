# server/core/command/commands/debug/PingCommand$Graph.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/PingCommand$Graph.java`

## Types

### class `Graph`

```java
class Graph extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `int height`
- `DefaultArg<Integer> heightArg`  
  _final_
- `String historyLengthFormatted`
- `long[] historyTimestamps`
- `long[] historyValues`
- `int i`
- `long max`
- `Message message`
- `long min`
- `long period`
- `long[] periods`
- `PacketHandler.PingInfo pingInfo`
- `HistoricMetric pingMetricSet`
- `StringBuilder sb`
- `long startNanos`
- `int width`
- `DefaultArg<Integer> widthArg`  
  _final_

#### Methods / Constructors

- **ctor** `calculateMax(i)`
- **ctor** `calculateMin(i)`
- **ctor** `empty()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int i = 0; i < periods.length; i++)`
- **ctor** `getPeriodsNanos()`
- **ctor** `getPingInfo(pingType)`
- **ctor** `getPingMetricSet()`
- **ctor** `getTimestamps(i)`
- **ctor** `getValues(i)`
- **method** `public Graph()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `nanoTime()`
- **ctor** `sendMessage(message)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **method** `new StringBuilder()`
- **ctor** `super("graph", "server.commands.ping.graph.desc")`
- **ctor** `timeUnitToString(period, TimeUnit.NANOSECONDS, true)`

