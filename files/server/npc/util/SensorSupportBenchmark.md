# server/npc/util/SensorSupportBenchmark.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/SensorSupportBenchmark.java`

## Types

### class `SensorSupportBenchmark`

```java
public class SensorSupportBenchmark
```

#### Fields

- `String DEFAULT_COLUMN_FORMAT_HEADER`  
  _final_
- `String DEFAULT_COLUMN_FORMAT_VALUE`  
  _final_
- `char DEFAULT_COLUMN_SEPARATOR`  
  _final_
- `String[] DEFAULT_COLUMNS_LOS`  
  _final_
- `String[] DEFAULT_COLUMNS_UPDATE`  
  _final_
- `long distanceMaxValue`
- `long distanceMaxValueAvoidance`
- `long distanceMaxValueSorted`
- `long distanceMinValue`
- `long distanceMinValueAvoidance`
- `long distanceMinValueSorted`
- `DiscreteValueRecorder entityCount`  
  _protected_
- `DiscreteValueRecorder entityDistance`  
  _protected_
- `DiscreteValueRecorder entityDistanceAvoidance`  
  _protected_
- `DiscreteValueRecorder entityDistanceSorted`  
  _protected_
- `TimeRecorder entityGetTime`  
  _protected_
- `return false`
- `ContinuousValueRecorder friendlyBlockingCacheHit`  
  _protected_
- `long friendlyBlockingCacheHitTick`  
  _protected_
- `DiscreteValueRecorder friendlyBlockingTest`  
  _protected_
- `long friendlyBlockingTestTick`  
  _protected_
- `ContinuousValueRecorder inverseLosCacheHit`  
  _protected_
- `long inverseLosCacheHitTick`  
  _protected_
- `DiscreteValueRecorder inverseLosTest`  
  _protected_
- `long inverseLosTestTick`  
  _protected_
- `ContinuousValueRecorder losCacheHit`  
  _protected_
- `long losCacheHitTick`  
  _protected_
- `DiscreteValueRecorder losTest`  
  _protected_
- `long losTestTick`  
  _protected_
- `TimeRecorder losTestTime`  
  _protected_
- `DiscreteValueRecorder playerCount`  
  _protected_
- `DiscreteValueRecorder playerDistance`  
  _protected_
- `DiscreteValueRecorder playerDistanceAvoidance`  
  _protected_
- `DiscreteValueRecorder playerDistanceSorted`  
  _protected_
- `TimeRecorder playerGetTime`  
  _protected_
- `return true`

#### Methods / Constructors

- **method** `void collectEntityList(long getNanos, double maxEntityDistanceSorted, double maxEntityDistance, double maxEntityDistanceAvoidance, int numEntities)`  
  _public_
- **method** `void collectFriendlyBlockingTest(boolean cacheHit)`  
  _public_
- **method** `void collectInverseLosTest(boolean cacheHit)`  
  _public_
- **method** `void collectLosTest(boolean cacheHit, long time)`  
  _public_
- **method** `void collectPlayerList(long getNanos, double maxPlayerDistanceSorted, double maxPlayerDistance, double maxPlayerDistanceAvoidance, int numPlayers)`  
  _public_
- **method** `new ContinuousValueRecorder()`
- **method** `new ContinuousValueRecorder()`
- **method** `new ContinuousValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **method** `new DiscreteValueRecorder()`
- **ctor** `format("|%-6.6s", new Object[] { kind })`
- **method** `void formatHeaderLoS(@Nonnull Formatter formatter)`  
  _public_
- **method** `void formatHeaderUpdateTimes(@Nonnull Formatter formatter)`  
  _public_
- **method** `boolean formatValuesLoS(@Nonnull Formatter formatter)`  
  _public_
- **ctor** `formatValuesUpdateTime(formatter, "Player", this.playerGetTime, this.playerCount, this.playerDistanceSorted, this.playerDistance, this.playerDistanceAvoidance)`
- **ctor** `formatValuesUpdateTime(formatter, "Entity", this.entityGetTime, this.entityCount, this.entityDistanceSorted, this.entityDistance, this.entityDistanceAvoidance)`
- **method** `void formatValuesUpdateTime(@Nonnull Formatter formatter, String kind, @Nonnull TimeRecorder getTime, @Nonnull DiscreteValueRecorder count, @Nonnull DiscreteValueRecorder distanceSorted, @Nonnull DiscreteValueRecorder distance, @Nonnull DiscreteValueRecorder distanceAvoidance)`  
  _public_
- **method** `void formatValuesUpdateTimeEntity(@Nonnull Formatter formatter)`  
  _public_
- **method** `void formatValuesUpdateTimePlayer(@Nonnull Formatter formatter)`  
  _public_
- **ctor** `getMaxValue()`
- **ctor** `getMaxValue()`
- **ctor** `getMaxValue()`
- **ctor** `getMinValue()`
- **ctor** `getMinValue()`
- **ctor** `getMinValue()`
- **method** `boolean haveUpdateTimes()`  
  _public_
- **ctor** `if(cacheHit)`
- **ctor** `record(numPlayers)`
- **ctor** `record(numEntities)`
- **ctor** `record(this.losTestTick)`
- **ctor** `record(this.losCacheHitTick / this.losTestTick)`
- **ctor** `record(this.inverseLosTestTick)`
- **ctor** `record(this.inverseLosCacheHitTick / this.inverseLosTestTick)`
- **ctor** `record(this.friendlyBlockingTestTick)`
- **ctor** `record(this.friendlyBlockingCacheHitTick / this.friendlyBlockingTestTick)`
- **ctor** `recordNanos(getNanos)`
- **ctor** `recordNanos(getNanos)`
- **ctor** `recordNanos(time)`
- **method** `void tickDone()`  
  _public_
- **method** `new TimeRecorder()`
- **method** `new TimeRecorder()`
- **method** `new TimeRecorder()`

