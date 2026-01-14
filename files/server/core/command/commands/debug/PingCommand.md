# server/core/command/commands/debug/PingCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/PingCommand.java`

## Types

### class `PingCommand`

```java
public class PingCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `double average`
- `double average`
- `FlagArg detailFlag`  
  _final_
- `int height`
- `DefaultArg<Integer> heightArg`  
  _final_
- `HistoricMetric historicMetric`
- `HistoricMetric historicMetric`
- `String historyLengthFormatted`
- `long[] historyTimestamps`
- `long[] historyValues`
- `int i`
- `int i`
- `String length`
- `String length`
- `long max`
- `long max`
- `long max`
- `Message message`
- `Message MESSAGE_COMMANDS_PING_HISTORY_CLEARED`  
  _final_
- `long min`
- `long min`
- `long min`
- `Message msg`
- `Message msg`
- `long period`
- `long[] periods`
- `long[] periods`
- `PacketHandler.PingInfo pingInfo`
- `PacketHandler.PingInfo pingInfo`
- `HistoricMetric pingMetricSet`
- `StringBuilder sb`
- `long startNanos`
- `String value`
- `String value`
- `int width`
- `DefaultArg<Integer> widthArg`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "reset" })`
- **ctor** `calculateMax(i)`
- **ctor** `calculateMax(0)`
- **ctor** `calculateMax(i)`
- **ctor** `calculateMin(i)`
- **ctor** `calculateMin(0)`
- **ctor** `calculateMin(i)`
- **ctor** `clear()`
- **method** `public Clear()`
- **ctor** `empty()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int i = 0; i < periods.length; i++)`
- **ctor** `for(int i = 0; i < periods.length; i++)`
- **ctor** `getAverage(i)`
- **ctor** `getAverage(0)`
- **ctor** `getPeriodsNanos()`
- **ctor** `getPeriodsNanos()`
- **ctor** `getPingInfo(pingType)`
- **ctor** `getPingInfo(pingType)`
- **ctor** `getPingMetricSet()`
- **ctor** `getPingMetricSet()`
- **ctor** `getPingMetricSet()`
- **ctor** `getTimestamps(i)`
- **ctor** `getValues(i)`
- **method** `public Graph()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `nanoTime()`
- **method** `public PingCommand()`
- **ctor** `sendDetailedMessage(context, playerRef)`
- **method** `void sendDetailedMessage(@Nonnull CommandContext context, @Nonnull PlayerRef playerRef)`  
  _private_
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_PING_HISTORY_CLEARED)`
- **ctor** `sendMessage(message)`
- **ctor** `sendShortMessage(context, playerRef)`
- **method** `void sendShortMessage(@Nonnull CommandContext context, @Nonnull PlayerRef playerRef)`  
  _private_
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `simpleTimeUnitFormat(min, average, max, PacketHandler.PingInfo.TIME_UNIT, TimeUnit.MILLISECONDS, 3)`
- **ctor** `simpleTimeUnitFormat(min, average, max, PacketHandler.PingInfo.TIME_UNIT, TimeUnit.MILLISECONDS, 3)`
- **method** `new StringBuilder()`
- **ctor** `super("ping", "server.commands.ping.desc")`
- **ctor** `super("clear", "server.commands.ping.clear.desc")`
- **ctor** `super("graph", "server.commands.ping.graph.desc")`
- **ctor** `timeUnitToString(periods[i], TimeUnit.NANOSECONDS, true)`
- **ctor** `timeUnitToString(1L, TimeUnit.SECONDS, true)`
- **ctor** `timeUnitToString(period, TimeUnit.NANOSECONDS, true)`
- **ctor** `translation("server.commands.ping.historyCleared")`
- **ctor** `withFlagArg("detail", "server.commands.ping.detail.desc")`

### class `Clear`

```java
static class Clear extends AbstractTargetPlayerCommand /* */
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

### class `Graph`

```java
static class Graph extends AbstractTargetPlayerCommand /* */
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

