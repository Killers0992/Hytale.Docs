# server/core/modules/time/WorldTimeResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/WorldTimeResource.java`

## Types

### class `WorldTimeResource`

```java
public class WorldTimeResource implements Resource<EntityStore> /* */
```

#### Fields

- `LocalDateTime _gameTimeLocalDateTime`  
  _private_
- `double advance`
- `int currentDay`
- `int currentHour`  
  _private_
- `UpdateTimeSettings currentSettings`  
  _final_
- `UpdateTime currentTimePacket`  
  _final_
- `float dawnRelativeProgress`
- `float dayDuration`
- `float daylightDuration`
- `double dayProgress`
- `int dayProgress`
- `double dayProgress`
- `int DAYS_PER_YEAR`  
  _final_
- `Instant dayStart`
- `float DAYTIME_PORTION_PERCENTAGE`  
  _final_
- `int DAYTIME_SECONDS`  
  _final_
- `int daytimeDurationSeconds`
- `int daytimeDurationSeconds`
- `double daytimeRate`
- `MoonPhaseChangeEvent event`
- `double f0`
- `double f1`
- `return false`
- `Instant gameTime`  
  _private_
- `float halfDaylightDuration`
- `float halfNight`
- `float halfNightDuration`
- `int HOURS_PER_DAY`  
  _final_
- `float inverseAllDaylightDay`
- `float inverseAllNightDay`
- `float inverseAllNightDay`
- `double m0`
- `double m1`
- `Instant MAX_TIME`  
  _final_
- `int moonPhase`  
  _private_
- `long NANOS_PER_DAY`  
  _final_
- `Instant newGameTime`
- `float nightDuration`
- `float nightDuration`
- `int NIGHTTIME_SECONDS`  
  _final_
- `int nighttimeDurationSeconds`
- `int nighttimeDurationSeconds`
- `double nighttimeRate`
- `Instant oldGameTime`
- `double scaledTime`  
  _private_
- `int SECONDS_PER_DAY`  
  _final_
- `int secondsOfDay`
- `return settings`
- `float SHADOW_MAPPING_SAFE_ANGLE_LERP`  
  _final_
- `float SUN_HEIGHT`  
  _final_
- `double sunlightFactor`  
  _private_
- `Vector3f sunPosition`
- `return sunPosition`
- `int SUNRISE_SECONDS`  
  _final_
- `Instant temp`
- `UpdateTimeSettings tempSettings`  
  _final_
- `int totalDurationSeconds`
- `int totalDurationSeconds`
- `int totalMoonPhases`
- `int totalMoonPhases`
- `float tweakedSunHeight`
- `boolean USE_SHADOW_MAPPING_SAFE_ANGLE`  
  _final_
- `boolean wasTimePausedChanged`
- `int weekDay`
- `long whole`
- `World world`
- `WorldConfig worldGameplayConfig`
- `WorldConfig worldGameplayConfig`
- `WorldConfig worldGameplayConfig`
- `WorldTimeResource worldTimeComponent`
- `return worldTimeComponent`
- `double x0`
- `double x1`
- `Instant ZERO_YEAR`  
  _final_
- `ZoneOffset ZONE_OFFSET`  
  _final_

#### Methods / Constructors

- **ctor** `broadcastTimePacket(store)`
- **ctor** `broadcastTimePacket(store)`
- **method** `void broadcastTimePacket(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `floor(x0 / totalDurationSeconds)`
- **ctor** `floorMod(x0, totalDurationSeconds)`
- **ctor** `floorMod(x1, totalDurationSeconds)`
- **ctor** `get(ChronoField.SECOND_OF_DAY)`
- **ctor** `get(ChronoField.SECOND_OF_DAY)`
- **method** `int getCurrentHour()`  
  _public_
- **ctor** `getDayOfYear()`
- **method** `float getDayProgress()`  
  _public_
- **ctor** `getDaytimeDurationSeconds()`
- **ctor** `getDaytimeDurationSeconds()`
- **ctor** `getDaytimeDurationSeconds()`
- **ctor** `getEpochSecond()`
- **method** `LocalDateTime getGameDateTime()`  
  _public_
- **method** `Instant getGameTime()`  
  _public_
- **ctor** `getHour()`
- **method** `int getMoonPhase()`  
  _public_
- **ctor** `getNano()`
- **ctor** `getNighttimeDurationSeconds()`
- **ctor** `getNighttimeDurationSeconds()`
- **ctor** `getNighttimeDurationSeconds()`
- **method** `WorldTimeResource> getResourceType()`
- **ctor** `getSeconds()`
- **method** `double getSecondsPerTick(World world)`  
  _static_
- **method** `Vector3f getSunDirection()`  
  _public_
- **method** `double getSunlightFactor()`  
  _public_
- **ctor** `getTotalMoonPhases()`
- **ctor** `getTotalMoonPhases()`
- **ctor** `getTotalMoonPhases()`
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **ctor** `getWorldConfig()`
- **ctor** `getWorldConfig()`
- **ctor** `getWorldTimeResourceType()`
- **ctor** `if(secondsOfDay >= SUNRISE_SECONDS && secondsOfDay < SUNRISE_SECONDS + DAYTIME_SECONDS)`
- **ctor** `if(moonPhase != this.moonPhase)`
- **ctor** `if(dayProgress < 0.5D)`
- **ctor** `if(weekDay == 0)`
- **ctor** `if(minMoonPhase > maxMoonPhase)`
- **ctor** `if(dayProgress <= halfNight)`
- **ctor** `if(dayProgress <= dayDuration)`
- **ctor** `if(minTime > maxTime)`
- **ctor** `if(minTime > maxTime)`
- **ctor** `if(dayTime < halfNightDuration)`
- **method** `else if(dayTime > HOURS_PER_DAY - halfNightDuration)`
- **method** `new IllegalArgumentException("Day time must be between 0 and 1")`
- **method** `new InstantData()`
- **method** `Instant instantDataToInstant(@Nonnull InstantData instantData)`  
  _static_
- **method** `InstantData instantToInstantData(@Nonnull Instant instant)`  
  _static_
- **method** `boolean isDayTimeWithinRange(double minTime, double maxTime)`  
  _public_
- **ctor** `isGameTimePaused()`
- **method** `boolean isMoonPhaseWithinRange(@Nonnull World world, int minMoonPhase, int maxMoonPhase)`  
  _public_
- **method** `boolean isScaledDayTimeWithinRange(double minTime, double maxTime)`  
  _public_
- **method** `boolean isYearWithinRange(double minTime, double maxTime)`  
  _public_
- **ctor** `lerp(0.0F, 0.25F, dayProgress / halfNight)`
- **ctor** `lerp(0.25F, 0.75F, dayProgress / dayDuration)`
- **ctor** `lerp(0.75F, 1.0F, dayProgress / halfNight)`
- **ctor** `lerp(sunPosition.x, Vector3f.DOWN.x, 0.35F)`
- **ctor** `lerp(sunPosition.y, Vector3f.DOWN.y, 0.35F)`
- **ctor** `lerp(sunPosition.z, Vector3f.DOWN.z, 0.35F)`
- **method** `new MoonPhaseChangeEvent(moonPhase)`
- **ctor** `normalize()`
- **ctor** `ofEpochSecond(31553789759L, 99999999L)`
- **ctor** `ofEpochSecond(instantData.seconds, instantData.nanos)`
- **ctor** `ofInstant(gameTime, ZONE_OFFSET)`
- **ctor** `parse("0001-01-01T00:00:00.00Z")`
- **ctor** `scale(-1.0F)`
- **method** `void sendTimePackets(@Nonnull PlayerRef playerRef)`  
  _public_
- **method** `void setDayTime(double dayTime, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void setGameTime(@Nonnull Instant gameTime, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setGameTime(newGameTime, world, store)`
- **ctor** `setGameTime0(temp)`
- **method** `void setGameTime0(@Nonnull Instant gameTime)`  
  _public_
- **ctor** `setGameTime0(gameTime)`
- **method** `void setMoonPhase(int moonPhase, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setMoonPhase(totalMoonPhases - 1, componentAccessor)`
- **ctor** `setMoonPhase(weekDay - 1, componentAccessor)`
- **ctor** `setMoonPhase(weekDay, componentAccessor)`
- **method** `void tick(float dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `toDays()`
- **ctor** `toHours()`
- **ctor** `toNanos()`
- **method** `String toString()`  
  _public_
- **ctor** `truncatedTo(ChronoUnit.DAYS)`
- **method** `void updateMoonPhase(@Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `updateScaledTime(dayProgress, dayDuration, halfNight)`
- **method** `void updateScaledTime(float dayProgress, float dayDuration, float halfNight)`  
  _private_
- **ctor** `updateSunlightFactor(dayProgress, halfNight)`
- **method** `void updateSunlightFactor(int dayProgress, float halfNight)`  
  _private_
- **method** `new UpdateTime()`
- **ctor** `updateTimePacket(this.currentTimePacket)`
- **method** `void updateTimePacket(@Nonnull UpdateTime currentTimePacket)`  
  _public_
- **method** `new UpdateTimeSettings()`
- **method** `new UpdateTimeSettings()`
- **ctor** `updateTimeSettingsPacket(this.currentSettings, world)`
- **method** `UpdateTimeSettings updateTimeSettingsPacket(@Nonnull UpdateTimeSettings settings, @Nonnull World world)`  
  _static_
- **ctor** `within(this.moonPhase, minMoonPhase, maxMoonPhase)`
- **ctor** `within(dayProgress, minTime, maxTime)`
- **ctor** `within(this.scaledTime, minTime, maxTime)`
- **method** `new WorldTimeResource()`

