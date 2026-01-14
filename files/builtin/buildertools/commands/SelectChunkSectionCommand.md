# builtin/buildertools/commands/SelectChunkSectionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/SelectChunkSectionCommand.java`

## Types

### class `SelectChunkSectionCommand`

```java
public class SelectChunkSectionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `Vector3i max`
- `Vector3i min`
- `Player playerComponent`
- `Vector3d position`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **method** `public SelectChunkSectionCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("selectchunksection", "server.commands.selectchunksection.desc")`
- **method** `new Vector3i(chunkX << 5, chunkY << 5, chunkZ << 5)`

