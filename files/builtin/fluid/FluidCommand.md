# builtin/fluid/FluidCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidCommand.java`

## Types

### class `FluidCommand`

```java
public class FluidCommand extends AbstractCommandCollection
```

#### Fields

- `Vector3i blockTarget`
- `Vector3i blockTarget`
- `Vector3i blockTarget`
- `ChunkSection chunkSection`
- `ChunkStore chunkStore`
- `ChunkStore chunkStore`
- `ChunkStore chunkStore`
- `int cx`
- `int cy`
- `int cz`
- `Integer finalLevel`
- `Integer finalLevel`
- `RequiredArg<Fluid> fluid`  
  _final_
- `Fluid fluid`
- `Fluid fluid`
- `RequiredArg<Fluid> fluid`  
  _final_
- `Fluid fluid`
- `SingleArgumentType<Fluid> FLUID_ARG`  
  _final_
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `int index`
- `int index`
- `int index`
- `RequiredArg<Integer> level`  
  _final_
- `Integer level`
- `byte level`
- `RequiredArg<Integer> level`  
  _final_
- `Integer level`
- `int maxCX`
- `int maxCY`
- `int maxCZ`
- `int maxX`
- `int maxY`
- `int maxZ`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_NO_SECTION_COMPONENT`  
  _final_
- `Message MESSAGE_COMMANDS_NO_SECTION_COMPONENT`  
  _final_
- `Message MESSAGE_COMMANDS_SET_UNKNOWN_FLUID`  
  _final_
- `Message MESSAGE_COMMANDS_SET_UNKNOWN_FLUID`  
  _final_
- `int minCX`
- `int minCY`
- `int minCZ`
- `int minX`
- `int minY`
- `int minZ`
- `RelativeIntPosition offset`
- `RelativeIntPosition offset`
- `RelativeIntPosition offset`
- `Vector3i pos`
- `Vector3i pos`
- `Vector3i pos`
- `RequiredArg<Integer> radius`  
  _final_
- `Integer radius`
- `int relMaxX`
- `< relMaxX`
- `int relMaxY`
- `< relMaxY`
- `int relMaxZ`
- `< relMaxZ`
- `int relMinX`
- `int relMinY`
- `int relMinZ`
- `ChunkSection sectionComp`
- `Store<ChunkStore> sectionStore`
- `Store<ChunkStore> sectionStore`
- `Store<ChunkStore> sectionStore`
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `new AssetArgumentType("Fluid", Fluid.class, "")`
- **ctor** `chunkCoordinate(minX)`
- **ctor** `chunkCoordinate(maxX)`
- **ctor** `chunkCoordinate(minY)`
- **ctor** `chunkCoordinate(maxY)`
- **ctor** `chunkCoordinate(minZ)`
- **ctor** `chunkCoordinate(maxZ)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public FluidCommand()`
- **ctor** `for(int cx = minCX; cx <= maxCX; cx++)`
- **ctor** `for(int cz = minCZ; cz <= maxCZ; cz++)`
- **ctor** `for(int cy = minCY; cy <= maxCY; cy++)`
- **ctor** `for(int y = relMinY; y < relMaxY; y++)`
- **ctor** `for(int z = relMinZ; z < relMaxZ; z++)`
- **ctor** `for(int x = relMinX; x < relMaxX; x++)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **method** `public GetCommand()`
- **ctor** `getFluid(index)`
- **ctor** `getFluidLevel(index)`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluid == null)`
- **ctor** `if(fluidSection == null)`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluidSection == null)`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluid == null)`
- **ctor** `indexBlock(pos.x, pos.y, pos.z)`
- **ctor** `indexBlock(pos.x, pos.y, pos.z)`
- **ctor** `indexBlock(x, y, z)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `markNeedsSaving()`
- **ctor** `markNeedsSaving()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SET_UNKNOWN_FLUID)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NO_SECTION_COMPONENT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NO_SECTION_COMPONENT)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SET_UNKNOWN_FLUID)`
- **method** `public SetCommand()`
- **method** `public SetRadiusCommand()`
- **ctor** `setTicking(pos.x, pos.y, pos.z, true)`
- **ctor** `setTicking(pos.x, pos.y, pos.z, true)`
- **ctor** `super("fluid", "Fluid debug commands")`
- **ctor** `super("set", "Changes the fluid at the target position")`
- **ctor** `super("get", "Gets the fluid at the target position")`
- **ctor** `super("setradius", "Changes the fluid at the player position in a given radius")`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `translation("server.commands.set.unknownFluid")`
- **ctor** `translation("server.commands.noSectionComponent")`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `translation("server.commands.noSectionComponent")`
- **ctor** `translation("server.commands.set.unknownFluid")`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`

### class `SetCommand`

```java
static class SetCommand extends AbstractPlayerCommand /* */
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

### class `GetCommand`

```java
static class GetCommand extends AbstractPlayerCommand /* */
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

### class `SetRadiusCommand`

```java
static class SetRadiusCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3i blockTarget`
- `ChunkStore chunkStore`
- `int cx`
- `int cy`
- `int cz`
- `Integer finalLevel`
- `RequiredArg<Fluid> fluid`  
  _final_
- `Fluid fluid`
- `FluidSection fluidSection`
- `int index`
- `RequiredArg<Integer> level`  
  _final_
- `Integer level`
- `int maxCX`
- `int maxCY`
- `int maxCZ`
- `int maxX`
- `int maxY`
- `int maxZ`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK`  
  _final_
- `Message MESSAGE_COMMANDS_SET_UNKNOWN_FLUID`  
  _final_
- `int minCX`
- `int minCY`
- `int minCZ`
- `int minX`
- `int minY`
- `int minZ`
- `RelativeIntPosition offset`
- `Vector3i pos`
- `RequiredArg<Integer> radius`  
  _final_
- `Integer radius`
- `int relMaxX`
- `< relMaxX`
- `int relMaxY`
- `< relMaxY`
- `int relMaxZ`
- `< relMaxZ`
- `int relMinX`
- `int relMinY`
- `int relMinZ`
- `ChunkSection sectionComp`
- `Store<ChunkStore> sectionStore`
- `OptionalArg<RelativeIntPosition> targetOffset`  
  _final_
- `WorldChunk worldChunk`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `chunkCoordinate(minX)`
- **ctor** `chunkCoordinate(maxX)`
- **ctor** `chunkCoordinate(minY)`
- **ctor** `chunkCoordinate(maxY)`
- **ctor** `chunkCoordinate(minZ)`
- **ctor** `chunkCoordinate(maxZ)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int cx = minCX; cx <= maxCX; cx++)`
- **ctor** `for(int cz = minCZ; cz <= maxCZ; cz++)`
- **ctor** `for(int cy = minCY; cy <= maxCY; cy++)`
- **ctor** `for(int y = relMinY; y < relMaxY; y++)`
- **ctor** `for(int z = relMinZ; z < relMaxZ; z++)`
- **ctor** `for(int x = relMinX; x < relMaxX; x++)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getChunkStore()`
- **ctor** `if(blockTarget == null)`
- **ctor** `if(fluid == null)`
- **ctor** `indexBlock(x, y, z)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `markNeedsSaving()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_LOOKING_AT_BLOCK)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SET_UNKNOWN_FLUID)`
- **method** `public SetRadiusCommand()`
- **ctor** `setTicking(pos.x, pos.y, pos.z, true)`
- **ctor** `super("setradius", "Changes the fluid at the player position in a given radius")`
- **ctor** `thenAcceptAsync(section -> { /* */ Store<ChunkStore> sectionStore = section.getStore()`
- **ctor** `translation("server.commands.set.unknownFluid")`
- **ctor** `translation("server.commands.errors.playerNotLookingAtBlock")`
- **ctor** `withOptionalArg("offset", "", ArgTypes.RELATIVE_BLOCK_POSITION)`

