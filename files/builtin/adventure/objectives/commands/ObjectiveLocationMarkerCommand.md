# builtin/adventure/objectives/commands/ObjectiveLocationMarkerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveLocationMarkerCommand.java`

## Types

### class `ObjectiveLocationMarkerCommand`

```java
public class ObjectiveLocationMarkerCommand extends AbstractCommandCollection
```

#### Fields

- `Holder<EntityStore> holder`
- `RequiredArg<String> locationMarkerArg`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_LOCATION_MARKER_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_LOCATION_MARKER_DISABLED`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_LOCATION_MARKER_ENABLED`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_LOCATION_MARKER_NOT_FOUND`  
  _final_
- `Message MESSAGE_GENERAL_FAILED_DID_YOU_MEAN`  
  _final_
- `Model model`
- `String objectiveLocationMarkerId`
- `Ref<EntityStore> playerReference`
- `TransformComponent playerTransformComponent`
- `TransformComponent transform`
- `WorldConfig worldConfig`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "marker" })`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public AddLocationMarkerCommand()`
- **method** `public DisableLocationMarkerCommand()`
- **method** `public EnableLocationMarkerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getObjectiveLocationMarkerModel()`
- **ctor** `getReference()`
- **ctor** `getWorldConfig()`
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `newHolder()`
- **method** `public ObjectiveLocationMarkerCommand()`
- **ctor** `setObjectiveMarkersEnabled(true)`
- **ctor** `setObjectiveMarkersEnabled(false)`
- **ctor** `super("locationmarker", "server.commands.objective.locationMarker")`
- **ctor** `super("add", "server.commands.objective.locationMarker.add")`
- **ctor** `super("enable", "server.commands.objective.locationMarker.enable")`
- **ctor** `super("disable", "server.commands.objective.locationMarker.disable")`
- **ctor** `translation("server.commands.objective.locationMarker.notFound")`
- **ctor** `translation("server.general.failed.didYouMean")`
- **ctor** `translation("server.commands.objective.locationMarker.added")`
- **ctor** `translation("server.commands.objective.locationMarker.enabled")`
- **ctor** `translation("server.commands.objective.locationMarker.disabled")`

### class `AddLocationMarkerCommand`

```java
static class AddLocationMarkerCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Holder<EntityStore> holder`
- `RequiredArg<String> locationMarkerArg`  
  _final_
- `Model model`
- `String objectiveLocationMarkerId`
- `Ref<EntityStore> playerReference`
- `TransformComponent playerTransformComponent`
- `TransformComponent transform`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public AddLocationMarkerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getObjectiveLocationMarkerModel()`
- **ctor** `getReference()`
- **ctor** `newHolder()`
- **ctor** `super("add", "server.commands.objective.locationMarker.add")`

### class `EnableLocationMarkerCommand`

```java
static class EnableLocationMarkerCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public EnableLocationMarkerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setObjectiveMarkersEnabled(true)`
- **ctor** `super("enable", "server.commands.objective.locationMarker.enable")`

### class `DisableLocationMarkerCommand`

```java
static class DisableLocationMarkerCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public DisableLocationMarkerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setObjectiveMarkersEnabled(false)`
- **ctor** `super("disable", "server.commands.objective.locationMarker.disable")`

