# server/core/universe/world/commands/world/perf/WorldPerfCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/perf/WorldPerfCommand.java`

## Types

### class `WorldPerfCommand`

```java
public class WorldPerfCommand extends AbstractWorldCommand /* */
```

#### Fields

- `long adjustedDelta`
- `double adjustedDelta`
- `FlagArg allFlag`  
  _final_
- `double average`
- `double average`
- `FlagArg deltaFlag`  
  _final_
- `HistoricMetric historicMetric`
- `int i`
- `int i`
- `String length`
- `String length`
- `long max`
- `long max`
- `long min`
- `long min`
- `Message msg`
- `String padding`
- `String padding`
- `long[] periods`
- `double PRECISION`  
  _final_
- `boolean showAll`
- `boolean showDelta`
- `String tickLimitFormatted`
- `int tickStepNanos`
- `String value`
- `String value`

#### Methods / Constructors

- **ctor** `calculateMax(i)`
- **ctor** `calculateMax(i)`
- **ctor** `calculateMin(i)`
- **ctor** `calculateMin(i)`
- **ctor** `empty()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int i = 0; i < periods.length; i++)`
- **ctor** `for(int i = 0; i < periods.length; i++)`
- **ctor** `getAverage(i)`
- **ctor** `getAverage(i)`
- **ctor** `getBufferedTickLengthMetricSet()`
- **ctor** `getPeriodsNanos()`
- **ctor** `getTickStepNanos()`
- **ctor** `if(showDelta)`
- **ctor** `if(showDelta)`
- **ctor** `if(showAll)`
- **ctor** `provided(context)`
- **ctor** `provided(context)`
- **ctor** `sendMessage(msg)`
- **ctor** `simpleTimeUnitFormat(min, average, max, TimeUnit.NANOSECONDS, TimeUnit.MILLISECONDS, 3)`
- **ctor** `simpleTimeUnitFormat(tickStepNanos, TimeUnit.NANOSECONDS, 3)`
- **ctor** `simpleTimeUnitFormat(min, average, max, TimeUnit.NANOSECONDS, TimeUnit.MILLISECONDS, 3)`
- **ctor** `super("perf", "server.commands.world.perf.desc")`
- **ctor** `timeUnitToString(periods[i], TimeUnit.NANOSECONDS, true)`
- **ctor** `timeUnitToString(periods[i], TimeUnit.NANOSECONDS, true)`
- **method** `double tpsFromDelta(long delta, long min)`  
  _static_
- **method** `double tpsFromDelta(double delta, long min)`  
  _static_
- **ctor** `withFlagArg("all", "server.commands.world.perf.all.desc")`
- **ctor** `withFlagArg("delta", "server.commands.world.perf.delta.desc")`
- **method** `public WorldPerfCommand()`

