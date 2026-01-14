# builtin/adventure/objectives/commands/ObjectiveReachLocationMarkerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveReachLocationMarkerCommand.java`

## Types

### class `ObjectiveReachLocationMarkerCommand`

```java
public class ObjectiveReachLocationMarkerCommand extends AbstractCommandCollection
```

#### Fields

- `Holder<EntityStore> holder`
- `Message MESSAGE_COMMANDS_OBJECTIVE_REACH_LOCATION_MARKER_ADDED`  
  _final_
- `Message MESSAGE_COMMANDS_OBJECTIVE_REACH_LOCATION_MARKER_NOT_FOUND`  
  _final_
- `Message MESSAGE_GENERAL_FAILED_DID_YOU_MEAN`  
  _final_
- `Model model`
- `TransformComponent playerTransformComponent`
- `RequiredArg<String> reachLocationMarkerArg`  
  _final_
- `String reachLocationMarkerId`
- `TransformComponent transform`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public AddReachLocationMarkerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getObjectiveLocationMarkerModel()`
- **ctor** `newHolder()`
- **method** `public ObjectiveReachLocationMarkerCommand()`
- **ctor** `super("reachlocationmarker", "server.commands.objective.reachLocationMarker")`
- **ctor** `super("add", "server.commands.objective.reachLocationMarker.add")`
- **ctor** `translation("server.commands.objective.reachLocationMarker.notFound")`
- **ctor** `translation("server.general.failed.didYouMean")`
- **ctor** `translation("server.commands.objective.reachLocationMarker.added")`

### class `AddReachLocationMarkerCommand`

```java
static class AddReachLocationMarkerCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Holder<EntityStore> holder`
- `Model model`
- `TransformComponent playerTransformComponent`
- `RequiredArg<String> reachLocationMarkerArg`  
  _final_
- `String reachLocationMarkerId`
- `TransformComponent transform`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public AddReachLocationMarkerCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getObjectiveLocationMarkerModel()`
- **ctor** `newHolder()`
- **ctor** `super("add", "server.commands.objective.reachLocationMarker.add")`

