# builtin/buildertools/commands/PasteCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/PasteCommand.java`

## Types

### class `PasteCommand`

```java
public class PasteCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i blockPos`
- `ChunkStore chunkStore`
- `ChunkStore chunkStore`
- `Player playerComponent`
- `Player playerComponent`
- `Vector3d position`
- `Vector3d position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `RelativeIntPosition relativePos`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `floor(position.x)`
- **ctor** `floor(position.y)`
- **ctor** `floor(position.z)`
- **ctor** `get(context)`
- **ctor** `getBlockPosition(position, chunkStore)`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `public PasteAtPositionCommand()`
- **method** `public PasteCommand()`
- **ctor** `requirePermission("hytale.editor.selection.clipboard")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("paste", "server.commands.paste.desc")`
- **ctor** `super("server.commands.paste.desc")`
- **ctor** `withRequiredArg("position", "server.commands.paste.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

### class `PasteAtPositionCommand`

```java
static class PasteAtPositionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i blockPos`
- `ChunkStore chunkStore`
- `Player playerComponent`
- `Vector3d position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `RelativeIntPosition relativePos`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getBlockPosition(position, chunkStore)`
- **ctor** `getChunkStore()`
- **ctor** `getPosition()`
- **method** `public PasteAtPositionCommand()`
- **ctor** `super("server.commands.paste.desc")`
- **ctor** `withRequiredArg("position", "server.commands.paste.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

