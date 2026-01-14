# builtin/adventure/objectives/commands/ObjectiveLocationMarkerCommand$AddLocationMarkerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/commands/ObjectiveLocationMarkerCommand$AddLocationMarkerCommand.java`

## Types

### class `AddLocationMarkerCommand`

```java
public class AddLocationMarkerCommand extends AbstractPlayerCommand /* */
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

