# server/core/universe/world/commands/world/perf/WorldPerfGraphCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/perf/WorldPerfGraphCommand.java`

## Types

### class `WorldPerfGraphCommand`

```java
public class WorldPerfGraphCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Integer height`
- `DefaultArg<Integer> heightArg`  
  _final_
- `HistoricMetric historicMetric`
- `String historyLengthFormatted`
- `long[] historyTimestamps`
- `long[] historyValues`
- `int i`
- `Message msg`
- `long period`
- `long[] periods`
- `StringBuilder sb`
- `long startNano`
- `Integer width`
- `DefaultArg<Integer> widthArg`  
  _final_

#### Methods / Constructors

- **ctor** `empty()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int i = 0; i < periods.length; i++)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getBufferedTickLengthMetricSet()`
- **ctor** `getPeriodsNanos()`
- **ctor** `getTimestamps(i)`
- **ctor** `getValues(i)`
- **ctor** `insert("\n")`
- **ctor** `nanoTime()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder()`
- **ctor** `super("graph", "server.commands.world.perf.graph.desc")`
- **ctor** `timeUnitToString(period, TimeUnit.NANOSECONDS, true)`
- **method** `public WorldPerfGraphCommand()`

