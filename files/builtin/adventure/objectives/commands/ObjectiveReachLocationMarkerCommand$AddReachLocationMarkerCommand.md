# builtin/adventure/objectives/commands/ObjectiveReachLocationMarkerCommand$AddReachLocationMarkerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveReachLocationMarkerCommand$AddReachLocationMarkerCommand.java`

## Types

### class `AddReachLocationMarkerCommand`

```java
public class AddReachLocationMarkerCommand extends AbstractPlayerCommand /* */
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

