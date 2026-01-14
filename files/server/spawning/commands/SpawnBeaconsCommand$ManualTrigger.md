# server/spawning/commands/SpawnBeaconsCommand$ManualTrigger.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnBeaconsCommand$ManualTrigger.java`

## Types

### class `ManualTrigger`

```java
class ManualTrigger extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NO_SPOTS`  
  _final_
- `Message MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON`  
  _final_
- `FloodFillPositionSelector positionSelectorComponent`
- `SpawnBeacon spawnBeaconComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON)`
- **ctor** `if(positionSelectorComponent == null)`
- **ctor** `if(spawnBeaconComponent == null)`
- **method** `public ManualTrigger()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NO_SPOTS)`
- **ctor** `super("trigger", "server.commands.spawning.beacons.trigger.desc")`
- **ctor** `translation("server.commands.spawning.beacons.trigger.notBeacon")`
- **ctor** `translation("server.commands.spawning.beacons.trigger.no_spots")`

