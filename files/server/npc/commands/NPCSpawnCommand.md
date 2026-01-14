# server/npc/commands/NPCSpawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCSpawnCommand.java`

## Types

### class `NPCSpawnCommand`

```java
public class NPCSpawnCommand extends AbstractPlayerCommand
```

#### Fields

- `OptionalArg<String> bodyRotationArg`  
  _final_
- `BoundingBox boundingBoxComponent`
- `FlagArg bypassScaleLimitsArg`  
  _final_
- `int count`
- `< count`
- `OptionalArg<Integer> countArg`  
  _final_
- `EnumSet<RoleDebugFlags> debugFlags`
- `FlagArg facingRotationArg`  
  _final_
- `EnumSet<RoleDebugFlags> flags`
- `OptionalArg<String> flagsArg`  
  _final_
- `String flagsString`
- `OptionalArg<String> flockArg`  
  _final_
- `FlockAsset flockDefinition`
- `Integer flockSize`
- `String flockSizeString`
- `Boolean frozen`
- `FlagArg frozenArg`  
  _final_
- `Vector3f headRotation`
- `OptionalArg<String> headRotationArg`  
  _final_
- `HeadRotation headRotationComponent`
- `Holder<EntityStore> holder`
- `int i`
- `Model model`
- `ModelAsset modelAsset`
- `FlagArg nonRandomArg`  
  _final_
- `NPCEntity npc`
- `HeadRotation npcHeadRotationComponent`
- `NPCEntity> npcPair`
- `NPCEntity> npcPair`
- `NPCPlugin npcPlugin`
- `Vector3d npcPosition`
- `Ref<EntityStore> npcRef`
- `TransformComponent npcTransformComponent`
- `UUIDComponent npcUuidComponent`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `String[] parts`
- `String[] parts`
- `double PLAYER_FOOT_POINT_EPSILON`  
  _final_
- `Box playerBoundingBox`
- `Player playerComponent`
- `Vector3f playerHeadRotation`
- `Vector3d playerPosition`
- `PlayerRef playerRefComponent`
- `PlayerSkin playerSkin`
- `Vector3d position`
- `OptionalArg<String> positionSetArg`  
  _final_
- `Vector3d posOffset`
- `OptionalArg<String> posOffsetArg`  
  _final_
- `double radius`
- `OptionalArg<Double> radiusArg`  
  _final_
- `Random random`
- `FlagArg randomModelArg`  
  _final_
- `boolean randomRotation`
- `FlagArg randomRotationArg`  
  _final_
- `RequiredArg<BuilderInfo> roleArg`  
  _final_
- `Builder<Role> roleBuilder`
- `int roleIndex`
- `BuilderInfo roleInfo`
- `Vector3f rotation`
- `Float scale`
- `OptionalArg<Float> scaleArg`  
  _final_
- `Integer size`
- `return size`
- `Store<EntityStore>> skinApplyingFunction`
- `ISpawnableWithModel spawnable`
- `SpawningContext spawningContext`
- `FlagArg spawnOnGroundArg`  
  _final_
- `Vector3d spawnPosition`
- `OptionalArg<Double> speedArg`  
  _final_
- `FlagArg testArg`  
  _final_
- `TransformComponent transformComponent`
- `Vector3d velocity`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `add(posOffset)`
- **ctor** `add(posOffset)`
- **ctor** `addAll(flags)`
- **ctor** `addEntity(holder, AddReason.LOAD)`
- **ctor** `assign(headRotation)`
- **ctor** `assign(x, y, z)`
- **ctor** `catch(IllegalArgumentException|IllegalStateException|NullPointerException e)`
- **ctor** `catch(NumberFormatException e)`
- **ctor** `catch(NumberFormatException e)`
- **ctor** `catch(NumberFormatException e)`
- **ctor** `clone()`
- **ctor** `createModel(playerSkin)`
- **ctor** `current()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `first()`
- **ctor** `first()`
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `forceValidation(roleIndex)`
- **ctor** `forceVelocity(velocity, null, false)`
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getAsset(str)`
- **ctor** `getBoundingBox()`
- **ctor** `getIndex()`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPreset("none")`
- **ctor** `getRotation()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(flockSize == null)`
- **ctor** `if(roleBuilder instanceof ISpawnableWithModel)`
- **ctor** `if(randomRotation)`
- **ctor** `if(posOffset != null)`
- **ctor** `if(position == null)`
- **ctor** `if(posOffset != null)`
- **ctor** `if(headRotation != null)`
- **ctor** `if(count > 1)`
- **ctor** `if(parts.length != 3)`
- **ctor** `if(parts.length != 3)`
- **ctor** `if(flockDefinition == null)`
- **method** `new IllegalArgumentException("Can't find a matching role builder")`
- **method** `new IllegalArgumentException("Role builder must support ISpawnableWithModel interface")`
- **method** `new IllegalArgumentException("Abstract role templates cannot be spawned directly - a variant needs to be created!")`
- **ctor** `newPosition()`
- **method** `public NPCSpawnCommand()`
- **ctor** `parseFlockSize(context, flockSizeString)`
- **method** `Integer parseFlockSize(@Nonnull CommandContext context, @Nonnull String str)`  
  _private_
- **method** `Vector3d parseVector3d(@Nonnull CommandContext context, @Nonnull String str)`  
  _private_
- **method** `Vector3f parseVector3f(@Nonnull CommandContext context, @Nonnull String str)`  
  _private_
- **ctor** `removeEntity(npcRef, RemoveReason.UNLOAD)`
- **ctor** `second()`
- **ctor** `second()`
- **ctor** `setRoleDebugFlags(debugFlags)`
- **ctor** `spawnEntity(store, roleIndex, spawnPosition, rotation, model, skinApplyingFunction)`
- **ctor** `spawnEntity(store, roleIndex, position, rotation, model, skinApplyingFunction)`
- **method** `new SpawningContext()`
- **method** `public SpawnPageCommand()`
- **ctor** `split(",")`
- **ctor** `split(",")`
- **ctor** `super("spawn", "server.commands.npc.spawn.desc")`
- **ctor** `super("server.commands.npc.spawn.page.desc")`
- **ctor** `tryGetCachedValidRole(roleIndex)`
- **ctor** `valueOf(str)`
- **method** `new Vector3d(Vector3d.ZERO)`
- **method** `new Vector3d(playerPosition)`
- **ctor** `withFlagArg("nonrandom", "server.commands.npc.spawn.random.desc")`
- **ctor** `withFlagArg("randomRotation", "server.commands.npc.spawn.randomRotation.desc")`
- **ctor** `withFlagArg("facingRotation", "server.commands.npc.spawn.facingRotation.desc")`
- **ctor** `withFlagArg("test", "server.commands.npc.spawn.test.desc")`
- **ctor** `withFlagArg("spawnOnGround", "server.commands.npc.spawn.spawnOnGround.desc")`
- **ctor** `withFlagArg("frozen", "server.commands.npc.spawn.frozen.desc")`
- **ctor** `withFlagArg("randomModel", "server.commands.npc.spawn.randomModel.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.npc.spawn.bypassScaleLimits.desc")`

### class `SpawnPageCommand`

```java
static class SpawnPageCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Player playerComponent`
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public SpawnPageCommand()`
- **ctor** `super("server.commands.npc.spawn.page.desc")`

