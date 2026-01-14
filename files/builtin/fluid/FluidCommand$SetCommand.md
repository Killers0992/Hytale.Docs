# builtin/fluid/FluidCommand$SetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidCommand$SetCommand.java`

## Types

### class `SetCommand`

```java
public class SetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i blockTarget`
- `ChunkSection chunkSection`
- `ChunkStore chunkStore`
- `Integer finalLevel`
- `RequiredArg<Fluid> fluid`  
  _final_
- `Fluid fluid`
- `FluidSection fluidSection`
- `int index`
- `RequiredArg<Integer> level`  
  _final_
- `Integer level`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_NO_SECTION_COMPONENT`  
  _final_
- `Message MESSAGE_COMMANDS_SET_UNKNOWN_FLUID`  
  _final_
- `RelativeIntPosition offset`
- `Vector3i pos`
- `Store<ChunkStore> sectionStore`
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_
- `WorldChunk worldChunk`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getChunkStore()`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluid == null)`
- **ctor** `if(fluidSection == null)`
- **ctor** `indexBlock(pos.x, pos.y, pos.z)`
- **ctor** `markNeedsSaving()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SET_UNKNOWN_FLUID)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NO_SECTION_COMPONENT)`
- **method** `public SetCommand()`
- **ctor** `setTicking(pos.x, pos.y, pos.z, true)`
- **ctor** `super("set", "Changes the fluid at the target position")`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `translation("server.commands.set.unknownFluid")`
- **ctor** `translation("server.commands.noSectionComponent")`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`

