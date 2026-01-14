# server/core/modules/serverplayerlist/ServerPlayerListModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/serverplayerlist/ServerPlayerListModule.java`

## Types

### class `ServerPlayerListModule`

```java
public class ServerPlayerListModule extends JavaPlugin /* */
```

#### Fields

- `List<PlayerRef> allPlayers`
- `List<PlayerRef> allPlayers`
- `double average`
- `EventRegistry eventRegistry`
- `AddToServerPlayerList fullListPacket`
- `HistoricMetric historicMetric`
- `Holder<EntityStore> holder`
- `int index`
- `ServerPlayerListModule instance`  
  _static_
- `return instance`
- `PlayerRef joiningPlayerRef`
- `UUID joiningPlayerUuid`
- `PlayerRef leavingPlayerRef`
- `UUID leavingPlayerUuid`
- `PluginManifest MANIFEST`  
  _final_
- `AddToServerPlayerList newPlayerPacket`
- `UpdateServerPlayerListPing packet`
- `int PING_UPDATE_INTERVAL_SECONDS`  
  _final_
- `Object2IntOpenHashMap<UUID> pingMap`
- `PlayerRef playerRefComponent`
- `UUID playerUuid`
- `RemoveFromServerPlayerList removePacket`
- `ServerPlayerListPlayer[] serverListPlayers`
- `UpdateServerPlayerList updatePacket`
- `UUID worldUuid`

#### Methods / Constructors

- **method** `new AddToServerPlayerList(serverListPlayers)`
- **method** `void broadcastPingUpdates()`  
  _private_
- **ctor** `build()`
- **ctor** `createServerPlayerListPlayer(playerRef)`
- **method** `ServerPlayerListPlayer createServerPlayerListPlayer(@Nonnull PlayerRef playerRef)`  
  _static_
- **ctor** `for(PlayerRef playerRef : allPlayers)`
- **ctor** `for(PlayerRef playerRef : allPlayers)`
- **ctor** `for(PlayerRef playerRef : allPlayers)`
- **ctor** `for(PlayerRef playerRef : allPlayers)`
- **method** `ServerPlayerListModule get()`  
  _static_
- **ctor** `getAverage(0)`
- **ctor** `getEventRegistry()`
- **ctor** `getHolder()`
- **ctor** `getPingMetricSet()`
- **method** `int getPingValue(@Nonnull PacketHandler handler)`  
  _static_
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayers()`
- **ctor** `getPlayers()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `if(playerRefComponent == null)`
- **method** `void onPlayerAddedToWorld(@Nonnull AddPlayerToWorldEvent event)`  
  _private_
- **method** `void onPlayerConnect(@Nonnull PlayerConnectEvent event)`  
  _private_
- **method** `void onPlayerDisconnect(@Nonnull PlayerDisconnectEvent event)`  
  _private_
- **ctor** `register(PlayerConnectEvent.class, this::onPlayerConnect)`
- **ctor** `register(PlayerDisconnectEvent.class, this::onPlayerDisconnect)`
- **ctor** `registerGlobal(AddPlayerToWorldEvent.class, this::onPlayerAddedToWorld)`
- **method** `new RemoveFromServerPlayerList(new UUID[] { leavingPlayerUuid })`
- **ctor** `scheduleWithFixedDelay(this::broadcastPingUpdates, 10L, 10L, TimeUnit.SECONDS)`
- **method** `public ServerPlayerListModule(@Nonnull JavaPluginInit init)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

