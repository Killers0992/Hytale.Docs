# builtin/beds/sleep/systems/player/UpdateSleepPacketSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/beds/sleep/systems/player/UpdateSleepPacketSystem.java`

## Types

### class `UpdateSleepPacketSystem`

```java
public class UpdateSleepPacketSystem extends DelayedEntitySystem<EntityStore> /* */
```

#### Fields

- `int awakeCount`
- `UUID[] awakeSample`
- `List<UUID> awakeSampleList`
- `UUID[] EMPTY_UUIDS`  
  _final_
- `int MAX_SAMPLE_COUNT`  
  _final_
- `return null`
- `UpdateSleepState packet`
- `UpdateSleepState PACKET_NO_SLEEP_UI`  
  _final_
- `PlayerRef playerRef`
- `List<PlayerRef> playerRefs`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `boolean readyToSleep`
- `Ref<EntityStore> ref`
- `int sleepersCount`
- `SleepTracker sleepTracker`
- `Duration SPAN_BEFORE_BLACK_SCREEN`  
  _final_
- `World world`

#### Methods / Constructors

- **method** `SleepMultiplayer createSleepMultiplayer(Store<EntityStore> store)`  
  _private_
- **ctor** `createSleepPacket(store, index, archetypeChunk)`
- **method** `UpdateSleepState createSleepPacket(Store<EntityStore> store, int index, ArchetypeChunk<EntityStore> archetypeChunk)`  
  _private_
- **ctor** `for(PlayerRef playerRef : playerRefs)`
- **ctor** `generatePacketToSend(packet)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getWorld()`
- **ctor** `if(packet != null)`
- **ctor** `if(readyToSleep)`
- **ctor** `ofMillis(1200L)`
- **method** `new SleepMultiplayer(sleepersCount, awakeCount, awakeSample)`
- **ctor** `super(0.25F)`
- **method** `void tick(float dt, int index, @NonNullDecl ArchetypeChunk<EntityStore> archetypeChunk, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toArray(x$0 -> new UUID[x$0])`
- **method** `public UpdateSleepPacketSystem()`
- **method** `new UpdateSleepState(false, false, null, null)`

