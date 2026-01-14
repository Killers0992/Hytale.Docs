# server/core/modules/time/commands/TimeCommand$SetTimePeriodCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/commands/TimeCommand$SetTimePeriodCommand.java`

## Types

### class `SetTimePeriodCommand`

```java
class SetTimePeriodCommand extends AbstractWorldCommand /* */
```

#### Fields

- `float daylightHours`
- `float periodTime`
- `TimeCommand.TimeOfDay timeOfDay`  
  _final_
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `addAliases(timeOfDay.aliases)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `setPermissionGroup(null)`
- **method** `public SetTimePeriodCommand(@Nonnull TimeCommand.TimeOfDay timeOfDay)`

