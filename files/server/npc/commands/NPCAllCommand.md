# server/npc/commands/NPCAllCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCAllCommand.java`

## Types

### class `NPCAllCommand`

```java
public class NPCAllCommand extends AbstractPlayerCommand
```

#### Fields

- `int columns`
- `double distance`
- `OptionalArg<Double> distanceArg`  
  _final_
- `int index`
- `Message MESSAGE_COMMANDS_NPC_ALL_NO_ROLES_TO_SPAWN`  
  _final_
- `String name`
- `NPCPlugin npcModule`
- `NPCEntity> npcPair`
- `Ref<EntityStore> npcRef`
- `Vector3d pos`
- `Vector3d position`
- `double px`
- `double pz`
- `int roleIndex`
- `List<String> roles`
- `double squareSideLength`
- `double squareSideLengthHalf`
- `TransformComponent transformComponent`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `assign(x, y, z)`
- **ctor** `catch(Throwable t)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `first()`
- **ctor** `for(int index = 0; index < roles.size()`
- **ctor** `get()`
- **ctor** `get(index)`
- **ctor** `getIndex(name)`
- **ctor** `getPosition()`
- **ctor** `getRoleTemplateNames(true)`
- **ctor** `heightOverGround(world, x, z)`
- **method** `new IllegalStateException("No such valid role: " + name)`
- **ctor** `log("Error spawning NPC with role: %s", name, t)`
- **method** `public NPCAllCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_ALL_NO_ROLES_TO_SPAWN)`
- **ctor** `sort(String::compareToIgnoreCase)`
- **ctor** `spawnEntity(store, roleIndex, pos, null, null, null)`
- **ctor** `super("all", "server.commands.npc.all.desc", true)`
- **ctor** `translation("server.commands.npc.all.noRolesToSpawn")`
- **method** `new Vector3d()`

