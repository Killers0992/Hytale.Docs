# builtin/fluid/FluidCommand$GetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidCommand$GetCommand.java`

## Types

### class `GetCommand`

```java
public class GetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i blockTarget`
- `ChunkStore chunkStore`
- `Fluid fluid`
- `FluidSection fluidSection`
- `int index`
- `byte level`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_NO_SECTION_COMPONENT`  
  _final_
- `RelativeIntPosition offset`
- `Vector3i pos`
- `Store<ChunkStore> sectionStore`
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getChunkStore()`
- **method** `public GetCommand()`
- **ctor** `getFluid(index)`
- **ctor** `getFluidLevel(index)`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluidSection == null)`
- **ctor** `indexBlock(pos.x, pos.y, pos.z)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NO_SECTION_COMPONENT)`
- **ctor** `super("get", "Gets the fluid at the target position")`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `translation("server.commands.noSectionComponent")`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`

