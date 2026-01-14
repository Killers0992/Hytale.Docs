# server/npc/commands/NPCBlackboardCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand.java`

## Types

### class `NPCBlackboardCommand`

```java
public class NPCBlackboardCommand extends AbstractCommandCollection
```

#### Fields

- `Blackboard blackboard`
- `Blackboard blackboard`
- `Blackboard blackboard`
- `Blackboard blackboard`
- `Blackboard blackBoardResource`
- `BlockEventView blockEventView`
- `int blockIndex`
- `Vector3i blockPosition`
- `BlockPositionProvider blockPositionProviderComponent`
- `String blockSetId`
- `IntList blockSets`
- `BlockType blockType`
- `int blockX`
- `int blockY`
- `int blockZ`
- `RequiredArg<RelativeChunkPosition> chunkArg`  
  _final_
- `RequiredArg<RelativeChunkPosition> chunkArg`  
  _final_
- `long chunkIndex`
- `Vector2i chunkPosition`
- `Vector2i chunkPosition`
- `Ref<ChunkStore> chunkSection`
- `ChunkSection chunkSectionComponent`
- `Store<ChunkStore> chunkStore`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `int[] count`
- `int[] count`
- `int[] count`
- `Int2IntMap counts`
- `Set<Ref<EntityStore>> entities`
- `EntityWrappedArg entityArg`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `BlockPositionProvider entry`
- `int[] entryCount`
- `int i`
- `int i`
- `int i`
- `int index`
- `Message msg`
- `Message msg`
- `Message msg`
- `Message msg`
- `Message msg`
- `Message msg`
- `Message msg`
- `Message msg`
- `NPCEntity npc`
- `NPCEntity npc`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity npcEntity`
- `NPCEntity npcEntity`
- `Ref<EntityStore> npcRef`
- `Ref<EntityStore> npcRef`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> playerRef`
- `UUID playerUUID`
- `Vector3i position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `AndQuery<ChunkStore> query`
- `Ref<EntityStore> ref`
- `return ref`
- `Ref<EntityStore> ref`
- `return ref`
- `ReservationStatus reservationStatus`
- `InteractionView reservationView`
- `RequiredArg<Boolean> reserveArg`  
  _final_
- `String roleName`
- `String roleName`
- `StringBuilder sb`
- `StringBuilder sb`
- `StringBuilder sb`
- `StringBuilder sb`
- `StringBuilder sb`
- `StringBuilder sb`
- `StringBuilder sb`
- `StringBuilder sb`
- `BitSet searchedBlockSets`
- `BitSet searchedBlockSets`
- `boolean subsequent`
- `boolean subsequent`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `BlockTypeView view`
- `EntityEventView view`
- `ResourceView view`
- `long viewIndex`
- `long viewIndex`
- `int viewX`
- `int viewX`
- `int viewZ`
- `int viewZ`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `addReservation(playerUUID)`
- **ctor** `append('\n')`
- **ctor** `append(" Chunk sections:\n")`
- **ctor** `append(z)`
- **ctor** `append(" Partial blackboard grid coordinates: ")`
- **ctor** `append(", ")`
- **ctor** `append('\n')`
- **ctor** `append(" Chunk not loaded")`
- **ctor** `append(" No entry exists")`
- **ctor** `append(" Searched BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append(" ]\n Entries:\n")`
- **ctor** `append("\n Blocks:\n")`
- **ctor** `append(" Views:\n")`
- **ctor** `append('\n')`
- **ctor** `append(" No partial view exists")`
- **ctor** `append(" Searched BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append("] ")`
- **ctor** `append("!!!INVALID ENTITY!!!")`
- **ctor** `append("!!!NON-NPC ENTITY!!!\n")`
- **ctor** `append("\n BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append(blockSetId)`
- **ctor** `append(" ]\n")`
- **ctor** `append("\n BlockSets:\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n NPCGroups:\n")`
- **ctor** `append("\n")`
- **ctor** `append(" Views:\n")`
- **ctor** `append('\n')`
- **ctor** `append(" No resource view exists")`
- **ctor** `append('\n')`
- **ctor** `append("!!!INVALID ENTITY!!!")`
- **ctor** `append(": ")`
- **ctor** `append("!!!NON-NPC ENTITY!!!")`
- **ctor** `append('\n')`
- **ctor** `append(" ]")`
- **method** `public BlockEventsCommand()`
- **method** `public ChunkCommand()`
- **method** `public ChunksCommand()`
- **ctor** `clear()`
- **method** `public DropCommand()`
- **method** `public EntityEventsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(i = searchedBlockSets.nextSetBit(0)`
- **ctor** `for(i = searchedBlockSets.nextSetBit(0)`
- **ctor** `for(int i = 0; i < blockSets.size()`
- **ctor** `forEachView(BlockTypeView.class, entry -> count[0] = count[0] + 1)`
- **ctor** `forEachView(ResourceView.class, entry -> count[0] = count[0] + 1)`
- **ctor** `getAllBlockSets()`
- **ctor** `getBlackboardBlockTypeSets()`
- **ctor** `getBlockIndex()`
- **ctor** `getBlockSetCounts()`
- **ctor** `getChunkSectionReference(position.x, position.y, position.z)`
- **ctor** `getChunkStore()`
- **ctor** `getEntities()`
- **ctor** `getId()`
- **ctor** `getNPCRef(context, store)`
- **method** `Ref<EntityStore> getNPCRef(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getNPCRef(context, store)`
- **method** `Ref<EntityStore> getNPCRef(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getRoleName()`
- **ctor** `getRoleName()`
- **ctor** `getSearchedBlockSets()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getView(BlockTypeView.class, viewIndex)`
- **ctor** `getView(BlockEventView.class, 0L)`
- **ctor** `getView(EntityEventView.class, 0L)`
- **ctor** `getView(ResourceView.class, viewIndex)`
- **ctor** `getView(InteractionView.class, 0L)`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(chunkSection == null)`
- **ctor** `if(entry == null)`
- **ctor** `if(subsequent)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `if(view == null)`
- **ctor** `if(subsequent)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `if(npc == null)`
- **ctor** `if(i > 0)`
- **ctor** `if(view == null)`
- **ctor** `if(npc == null)`
- **ctor** `if(npcRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `if(npcRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `indexChunk(position.x, position.z)`
- **ctor** `indexView(chunkPosition.x, chunkPosition.y)`
- **ctor** `indexView(chunkPosition.x, chunkPosition.y)`
- **ctor** `insert("\n")`
- **ctor** `insert(", ")`
- **ctor** `insert("\n")`
- **ctor** `insert("\n")`
- **ctor** `insert("\n")`
- **ctor** `insert("\n")`
- **ctor** `insert(", ")`
- **ctor** `insert(", ")`
- **ctor** `insert(blockSetId)`
- **ctor** `insert(" ]\n")`
- **ctor** `insert("\n")`
- **ctor** `insert(" ]")`
- **method** `public NPCBlackboardCommand()`
- **ctor** `param("nb", count[0])`
- **ctor** `param("z", viewZ)`
- **ctor** `param("z", viewZ)`
- **ctor** `removeReservation(playerUUID)`
- **method** `public ReservationCommand()`
- **method** `public ReserveCommand()`
- **method** `public ResourceViewCommand()`
- **method** `public ResourceViewsCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard chunk info:\n")`
- **method** `new StringBuilder("Blackboard chunk entry " + chunkIndex)`
- **method** `new StringBuilder("Blackboard views:\n")`
- **method** `new StringBuilder("View (")`
- **method** `new StringBuilder("Block Event View:\n")`
- **method** `new StringBuilder("Entity Event View:\n")`
- **method** `new StringBuilder("Resource views:\n")`
- **method** `new StringBuilder("View (")`
- **ctor** `super("blackboard", "server.commands.npc.blackboard.desc")`
- **ctor** `super("chunks", "server.commands.npc.blackboard.chunks.desc")`
- **ctor** `super("chunk", "server.commands.npc.blackboard.chunk.desc")`
- **ctor** `super("drop", "server.commands.npc.blackboard.drop.desc")`
- **ctor** `super("views", "server.commands.npc.blackboard.views.desc")`
- **ctor** `super("view", "server.commands.npc.blackboard.view.desc")`
- **ctor** `super("blockevents", "server.commands.npc.blackboard.blockevents.desc")`
- **ctor** `super("entityevents", "server.commands.npc.blackboard.entityevents.desc")`
- **ctor** `super("resourceviews", "server.commands.npc.blackboard.resourceviews.desc")`
- **ctor** `super("resourceview", "server.commands.npc.blackboard.resourceview.desc")`
- **ctor** `super("reserve", "server.commands.npc.blackboard.reserve.desc")`
- **ctor** `super("reservation", "server.commands.npc.blackboard.reservation.desc")`
- **ctor** `translation("server.commands.npc.blackboard.views.title")`
- **ctor** `translation("server.commands.npc.blackboard.resourceviews.title")`
- **method** `public ViewCommand()`
- **method** `public ViewsCommand()`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`
- **ctor** `withRequiredArg("position", "server.commands.npc.blackboard.chunk.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`
- **ctor** `withRequiredArg("chunk", "server.commands.npc.blackboard.view.chunk.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`
- **ctor** `withRequiredArg("chunk", "server.commands.npc.blackboard.resourceview.chunk.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`
- **ctor** `xOfViewIndex(viewIndex)`
- **ctor** `xOfViewIndex(viewIndex)`
- **ctor** `zOfViewIndex(viewIndex)`
- **ctor** `zOfViewIndex(viewIndex)`

### class `ChunksCommand`

```java
static class ChunksCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockPositionProvider blockPositionProviderComponent`
- `ChunkSection chunkSectionComponent`
- `Store<ChunkStore> chunkStore`
- `int[] count`
- `int[] entryCount`
- `int index`
- `Message msg`
- `AndQuery<ChunkStore> query`
- `StringBuilder sb`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `append('\n')`
- **ctor** `append(" Chunk sections:\n")`
- **ctor** `append(z)`
- **method** `public ChunksCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `getStore()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `param("nb", count[0])`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard chunk info:\n")`
- **ctor** `super("chunks", "server.commands.npc.blackboard.chunks.desc")`

### class `ChunkCommand`

```java
static class ChunkCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Vector3i blockPosition`
- `long chunkIndex`
- `Ref<ChunkStore> chunkSection`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `BlockPositionProvider entry`
- `int i`
- `Message msg`
- `Vector3i position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `StringBuilder sb`
- `BitSet searchedBlockSets`
- `boolean subsequent`

#### Methods / Constructors

- **ctor** `append(" Partial blackboard grid coordinates: ")`
- **ctor** `append(", ")`
- **ctor** `append('\n')`
- **ctor** `append(" Chunk not loaded")`
- **ctor** `append(" No entry exists")`
- **ctor** `append(" Searched BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append(" ]\n Entries:\n")`
- **ctor** `append("\n Blocks:\n")`
- **method** `public ChunkCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(i = searchedBlockSets.nextSetBit(0)`
- **ctor** `getChunkSectionReference(position.x, position.y, position.z)`
- **ctor** `getChunkStore()`
- **ctor** `getSearchedBlockSets()`
- **ctor** `getStore()`
- **ctor** `if(chunkSection == null)`
- **ctor** `if(entry == null)`
- **ctor** `if(subsequent)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `indexChunk(position.x, position.z)`
- **ctor** `insert("\n")`
- **ctor** `insert(", ")`
- **ctor** `insert("\n")`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard chunk entry " + chunkIndex)`
- **ctor** `super("chunk", "server.commands.npc.blackboard.chunk.desc")`
- **ctor** `withRequiredArg("position", "server.commands.npc.blackboard.chunk.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

### class `DropCommand`

```java
static class DropCommand extends AbstractWorldCommand /* */
```

#### Methods / Constructors

- **ctor** `clear()`
- **method** `public DropCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `super("drop", "server.commands.npc.blackboard.drop.desc")`

### class `ViewsCommand`

```java
static class ViewsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `int[] count`
- `Message msg`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append(" Views:\n")`
- **ctor** `append('\n')`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `forEachView(BlockTypeView.class, entry -> count[0] = count[0] + 1)`
- **ctor** `insert("\n")`
- **ctor** `insert("\n")`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard views:\n")`
- **ctor** `super("views", "server.commands.npc.blackboard.views.desc")`
- **ctor** `translation("server.commands.npc.blackboard.views.title")`
- **method** `public ViewsCommand()`

### class `ViewCommand`

```java
static class ViewCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `String blockSetId`
- `IntList blockSets`
- `RequiredArg<RelativeChunkPosition> chunkArg`  
  _final_
- `Vector2i chunkPosition`
- `Int2IntMap counts`
- `Set<Ref<EntityStore>> entities`
- `int i`
- `int i`
- `Message msg`
- `NPCEntity npc`
- `StringBuilder sb`
- `BitSet searchedBlockSets`
- `boolean subsequent`
- `BlockTypeView view`
- `long viewIndex`
- `int viewX`
- `int viewZ`

#### Methods / Constructors

- **ctor** `append(" No partial view exists")`
- **ctor** `append(" Searched BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append("] ")`
- **ctor** `append("!!!INVALID ENTITY!!!")`
- **ctor** `append("!!!NON-NPC ENTITY!!!\n")`
- **ctor** `append("\n BlockSets: [ ")`
- **ctor** `append(", ")`
- **ctor** `append(blockSetId)`
- **ctor** `append(" ]\n")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(i = searchedBlockSets.nextSetBit(0)`
- **ctor** `for(int i = 0; i < blockSets.size()`
- **ctor** `getAllBlockSets()`
- **ctor** `getBlackboardBlockTypeSets()`
- **ctor** `getBlockSetCounts()`
- **ctor** `getEntities()`
- **ctor** `getId()`
- **ctor** `getView(BlockTypeView.class, viewIndex)`
- **ctor** `if(view == null)`
- **ctor** `if(subsequent)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `if(npc == null)`
- **ctor** `if(i > 0)`
- **ctor** `indexView(chunkPosition.x, chunkPosition.y)`
- **ctor** `insert("\n")`
- **ctor** `insert(", ")`
- **ctor** `insert(", ")`
- **ctor** `insert(blockSetId)`
- **ctor** `insert(" ]\n")`
- **ctor** `param("z", viewZ)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("View (")`
- **ctor** `super("view", "server.commands.npc.blackboard.view.desc")`
- **method** `public ViewCommand()`
- **ctor** `withRequiredArg("chunk", "server.commands.npc.blackboard.view.chunk.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`
- **ctor** `xOfViewIndex(viewIndex)`
- **ctor** `zOfViewIndex(viewIndex)`

### class `BlockEventsCommand`

```java
static class BlockEventsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockEventView blockEventView`
- `Message msg`
- `NPCEntity npcComponent`
- `String roleName`
- `StringBuilder sb`
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `append("\n BlockSets:\n")`
- **ctor** `append("\n")`
- **method** `public BlockEventsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getRoleName()`
- **ctor** `getUuid()`
- **ctor** `getView(BlockEventView.class, 0L)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Block Event View:\n")`
- **ctor** `super("blockevents", "server.commands.npc.blackboard.blockevents.desc")`

### class `EntityEventsCommand`

```java
static class EntityEventsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message msg`
- `NPCEntity npcComponent`
- `String roleName`
- `StringBuilder sb`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `EntityEventView view`

#### Methods / Constructors

- **ctor** `append("\n NPCGroups:\n")`
- **ctor** `append("\n")`
- **method** `public EntityEventsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getRoleName()`
- **ctor** `getUuid()`
- **ctor** `getView(EntityEventView.class, 0L)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Entity Event View:\n")`
- **ctor** `super("entityevents", "server.commands.npc.blackboard.entityevents.desc")`

### class `ResourceViewsCommand`

```java
static class ResourceViewsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `int[] count`
- `Message msg`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append(" Views:\n")`
- **ctor** `append('\n')`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `forEachView(ResourceView.class, entry -> count[0] = count[0] + 1)`
- **method** `public ResourceViewsCommand()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Resource views:\n")`
- **ctor** `super("resourceviews", "server.commands.npc.blackboard.resourceviews.desc")`
- **ctor** `translation("server.commands.npc.blackboard.resourceviews.title")`

### class `ResourceViewCommand`

```java
static class ResourceViewCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `int blockIndex`
- `BlockType blockType`
- `int blockX`
- `int blockY`
- `int blockZ`
- `RequiredArg<RelativeChunkPosition> chunkArg`  
  _final_
- `Vector2i chunkPosition`
- `Message msg`
- `NPCEntity npc`
- `StringBuilder sb`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `ResourceView view`
- `long viewIndex`
- `int viewX`
- `int viewZ`

#### Methods / Constructors

- **ctor** `append(" No resource view exists")`
- **ctor** `append('\n')`
- **ctor** `append("!!!INVALID ENTITY!!!")`
- **ctor** `append(": ")`
- **ctor** `append("!!!NON-NPC ENTITY!!!")`
- **ctor** `append('\n')`
- **ctor** `append(" ]")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getBlockIndex()`
- **ctor** `getUuid()`
- **ctor** `getView(ResourceView.class, viewIndex)`
- **ctor** `if(view == null)`
- **ctor** `if(npc == null)`
- **ctor** `indexView(chunkPosition.x, chunkPosition.y)`
- **ctor** `insert("\n")`
- **ctor** `insert(" ]")`
- **ctor** `param("z", viewZ)`
- **method** `public ResourceViewCommand()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("View (")`
- **ctor** `super("resourceview", "server.commands.npc.blackboard.resourceview.desc")`
- **ctor** `withRequiredArg("chunk", "server.commands.npc.blackboard.resourceview.chunk.desc", ArgTypes.RELATIVE_CHUNK_POSITION)`
- **ctor** `xOfViewIndex(viewIndex)`
- **ctor** `zOfViewIndex(viewIndex)`

### class `ReserveCommand`

```java
static class ReserveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity npcEntity`
- `Ref<EntityStore> npcRef`
- `return null`
- `return null`
- `return null`
- `return null`
- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `UUID playerUUID`
- `Ref<EntityStore> ref`
- `return ref`
- `RequiredArg<Boolean> reserveArg`  
  _final_
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `addReservation(playerUUID)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getNPCRef(context, store)`
- **method** `Ref<EntityStore> getNPCRef(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `if(npcRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `removeReservation(playerUUID)`
- **method** `public ReserveCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("reserve", "server.commands.npc.blackboard.reserve.desc")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

### class `ReservationCommand`

```java
static class ReservationCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Blackboard blackBoardResource`
- `EntityWrappedArg entityArg`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity npcEntity`
- `Ref<EntityStore> npcRef`
- `return null`
- `return null`
- `return null`
- `return null`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> ref`
- `return ref`
- `ReservationStatus reservationStatus`
- `InteractionView reservationView`
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getNPCRef(context, store)`
- **method** `Ref<EntityStore> getNPCRef(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getUuid()`
- **ctor** `getView(InteractionView.class, 0L)`
- **ctor** `if(npcRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **method** `public ReservationCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("reservation", "server.commands.npc.blackboard.reservation.desc")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

