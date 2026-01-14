# builtin/buildertools/commands/SelectChunkCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/SelectChunkCommand.java`

## Types

### class `SelectChunkCommand`

```java
public class SelectChunkCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int chunkX`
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
- **method** `public SelectChunkCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("selectchunk", "server.commands.selectchunk.desc")`
- **method** `new Vector3i(chunkX << 5, 0, chunkZ << 5)`

