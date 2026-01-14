# server/core/command/commands/debug/PacketStatsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/PacketStatsCommand.java`

## Types

### class `PacketStatsCommand`

```java
public class PacketStatsCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `PacketStatsRecorder.PacketStatsEntry entry`
- `PacketStatsRecorder.PacketStatsEntry entry`
- `return entry`
- `PacketStatsRecorder.PacketStatsEntry entry`
- `String entryName`
- `int i`
- `int i`
- `ObjectArrayList<String> list`
- `String name`
- `return null`
- `RequiredArg<String> packetArg`  
  _final_
- `PacketHandler packetHandler`
- `String packetName`
- `Message receivedRecent`
- `PacketStatsRecorder.RecentStats receivedRecently`
- `int receivedRecentlyCount`
- `Message receivedTotal`
- `PacketStatsRecorder recorder`
- `Message sentRecent`
- `PacketStatsRecorder.RecentStats sentRecently`
- `int sentRecentlyCount`
- `Message sentTotal`

#### Methods / Constructors

- **ctor** `add(name)`
- **ctor** `count()`
- **ctor** `count()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `findEntry(recorder, packetName)`
- **method** `PacketStatsRecorder.PacketStatsEntry findEntry(PacketStatsRecorder recorder, String name)`  
  _static_
- **ctor** `for(int i = 0; i < 512; i++)`
- **ctor** `for(int i = 0; i < 512; i++)`
- **ctor** `get(context)`
- **ctor** `getEntry(i)`
- **ctor** `getEntry(i)`
- **method** `List<String> getEntryNames(PacketStatsRecorder recorder)`  
  _static_
- **ctor** `getName()`
- **ctor** `getName()`
- **ctor** `getPacketHandler()`
- **ctor** `getPacketStatsRecorder()`
- **ctor** `getReceivedRecently()`
- **ctor** `getSentRecently()`
- **ctor** `if(recorder == null)`
- **ctor** `if(entry == null)`
- **ctor** `if(name != null)`
- **method** `new ObjectArrayList()`
- **method** `public PacketStatsCommand()`
- **ctor** `super("packetstats", "server.commands.packetStats.desc")`

