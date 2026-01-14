# builtin/mounts/MountGamePacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountGamePacketHandler.java`

## Types

### class `MountGamePacketHandler`

```java
public class MountGamePacketHandler implements SubPacketHandler
```

#### Fields

- `EntityStore entityStore`
- `MountedComponent mounted`
- `int mountEntityId`
- `IPacketHandler packetHandler`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `World world`

#### Methods / Constructors

- **ctor** `getExternalData()`
- **ctor** `getMountEntityId()`
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `void handle(DismountNPC packet)`  
  _public_
- **ctor** `if(mounted == null)`
- **method** `public MountGamePacketHandler(IPacketHandler packetHandler)`
- **method** `void registerHandlers()`  
  _public_
- **method** `new RuntimeException("Unable to process DismountNPC packet. Player ref is invalid!")`
- **ctor** `setMountEntityId(0)`

