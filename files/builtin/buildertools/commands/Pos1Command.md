# builtin/buildertools/commands/Pos1Command.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/Pos1Command.java`

## Types

### class `Pos1Command`

```java
public class Pos1Command extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i intTriple`
- `Player playerComponent`
- `Vector3d position`
- `TransformComponent transformComponent`
- `OptionalArg<Integer> xArg`  
  _final_
- `OptionalArg<Integer> yArg`  
  _final_
- `OptionalArg<Integer> zArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **method** `public Pos1Command()`
- **ctor** `requirePermission("hytale.editor.selection.use")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("pos1", "server.commands.pos1.desc")`

