# builtin/buildertools/commands/PasteCommand$PasteAtPositionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/PasteCommand$PasteAtPositionCommand.java`

## Types

### class `PasteAtPositionCommand`

```java
class PasteAtPositionCommand extends AbstractPlayerCommand /* */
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

