# builtin/teleport/components/TeleportHistory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/components/TeleportHistory.java`

## Types

### class `TeleportHistory`

```java
public class TeleportHistory implements Component<EntityStore> /* */
```

#### Fields

- `Deque<Waypoint> back`  
  _final_
- `TeleportHistory cloned`
- `return cloned`
- `< count`
- `Deque<Waypoint> forward`  
  _final_
- `int i`
- `int MAX_TELEPORT_HISTORY`  
  _final_
- `String message`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_NOT_FURTHER`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_BACK_TO_COORDINATES`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_BACK_TO_WAYPOINT`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_FORWARD_TO_COORDINATES`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_TELEPORTED_FORWARD_TO_WAYPOINT`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_WORLD_NOT_LOADED`  
  _final_
- `PlayerRef playerRef`
- `Waypoint point`
- `Vector3d pos`
- `Vector3d position`  
  _final_
- `int remainingInDirection`
- `Vector3f rotation`  
  _final_
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `World targetWorld`
- `int totalInOtherDirection`
- `String world`  
  _final_

#### Methods / Constructors

- **ctor** `addAll(this.back)`
- **ctor** `addAll(this.forward)`
- **method** `void append(@Nonnull World world, @Nonnull Vector3d pos, @Nonnull Vector3f rotation, @Nonnull String key)`  
  _public_
- **method** `void back(@Nonnull Ref<EntityStore> ref, int count)`  
  _public_
- **ctor** `clear()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `for(; i < count; i++)`
- **method** `void forward(@Nonnull Ref<EntityStore> ref, int count)`  
  _public_
- **method** `int getBackSize()`  
  _public_
- **method** `TeleportHistory> getComponentType()`
- **method** `int getForwardSize()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getTeleportHistoryComponentType()`
- **ctor** `getWorld(point.world)`
- **ctor** `go(store, ref, this.forward, this.back, count, true)`
- **ctor** `go(store, ref, this.back, this.forward, count, false)`
- **method** `void go(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Deque<Waypoint> from, @Nonnull Deque<Waypoint> to, int count, boolean isForward)`  
  _static_
- **ctor** `if(point == null)`
- **ctor** `if(targetWorld == null)`
- **ctor** `pop()`
- **ctor** `push(point)`
- **ctor** `push(point)`
- **ctor** `removeLast()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_NOT_FURTHER)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_WORLD_NOT_LOADED)`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **method** `public TeleportHistory()`
- **method** `new TeleportHistory()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `translation("server.commands.teleport.notFurther")`
- **ctor** `translation("server.commands.teleport.worldNotLoaded")`
- **ctor** `translation("server.commands.teleport.teleportedForwardToWaypoint")`
- **ctor** `translation("server.commands.teleport.teleportedBackToWaypoint")`
- **ctor** `translation("server.commands.teleport.teleportedForwardToCoordinates")`
- **ctor** `translation("server.commands.teleport.teleportedBackToCoordinates")`
- **method** `public Waypoint(@Nonnull String world, @Nonnull Vector3d position, @Nonnull Vector3f rotation, @Nonnull String message)`

### class `Waypoint`

```java
static class Waypoint
```

#### Fields

- `String message`  
  _final_
- `Vector3d position`  
  _final_
- `Vector3f rotation`  
  _final_
- `String world`  
  _final_

#### Methods / Constructors

- **method** `String toString()`  
  _public_
- **method** `public Waypoint(@Nonnull String world, @Nonnull Vector3d position, @Nonnull Vector3f rotation, @Nonnull String message)`

