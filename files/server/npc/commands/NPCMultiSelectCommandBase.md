# server/npc/commands/NPCMultiSelectCommandBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCMultiSelectCommandBase.java`

## Types

### class `NPCMultiSelectCommandBase`

```java
abstract class NPCMultiSelectCommandBase extends NPCWorldCommandBase /* */
```

#### Fields

- `float CONE_ANGLE_MAX`  
  _final_
- `float CONE_ANGLE_MIN`  
  _final_
- `OptionalArg<Float> coneAngleArg`  
  _final_
- `float coneAngleDeg`
- `float cosineConeAngle`
- `float DEFAULT_CONE_ANGLE`  
  _final_
- `float DEFAULT_RANGE`  
  _final_
- `Vector3d direction`
- `double distanceSq`
- `TransformComponent entityTransform`
- `Vector3d eyeDirection`
- `Vector3d eyePosition`
- `return false`
- `double lengthDirection`
- `boolean nearest`
- `FlagArg nearestArg`  
  _final_
- `double nearestDistanceSq`
- `Ref<EntityStore> nearestRef`
- `NPCEntity npc`
- `NPCEntity npc`
- `NPCEntity npc`
- `NPCEntity> npcEntityComponentType`
- `TransformComponent npcTransform`
- `Ref<EntityStore> playerRef`
- `TransformComponent playerTransform`
- `FlagArg presetCone30`  
  _final_
- `FlagArg presetCone30all`  
  _final_
- `FlagArg presetRay`  
  _final_
- `FlagArg presetSphere`  
  _final_
- `float range`
- `float RANGE_MAX`  
  _final_
- `float RANGE_MIN`  
  _final_
- `OptionalArg<Float> rangeArg`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `List<Ref<EntityStore>> refs`
- `String[] roles`
- `OptionalArg<String> rolesArg`  
  _final_
- `Set<String> roleSet`
- `String roleString`
- `return true`
- `Transform viewTransform`

#### Methods / Constructors

- **ctor** `add(role)`
- **ctor** `add(ref)`
- **ctor** `ensureIsNPC(context, store, ref)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `execute(context, npc, world, store, ref)`
- **ctor** `execute(context, npc, world, store, ref)`
- **ctor** `for(String role : roles)`
- **ctor** `for(Ref<EntityStore> ref : refs)`
- **ctor** `get(context)`
- **ctor** `getComponent(ref, npcEntityComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getDirection()`
- **ctor** `getFirst()`
- **ctor** `getPosition()`
- **ctor** `if(range < 0.0F || range > 2048.0F)`
- **ctor** `if(coneAngleDeg < 0.0F || coneAngleDeg > 180.0F)`
- **ctor** `if(coneAngleDeg == 0.0F)`
- **ctor** `if(cosineConeAngle <= -1.0F)`
- **ctor** `if(distanceSq < nearestDistanceSq)`
- **ctor** `length()`
- **method** `public NPCMultiSelectCommandBase(@Nonnull String name, @Nonnull String description)`
- **method** `public NPCMultiSelectCommandBase(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public NPCMultiSelectCommandBase(@Nonnull String description)`
- **ctor** `of(nearestRef)`
- **ctor** `processEntityList(context, world, store, refs)`
- **method** `void processEntityList(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull List<Ref<EntityStore>> refs)`  
  _protected_
- **ctor** `provided(context)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_NO_ENTITY_IN_VIEW)`
- **ctor** `split(",")`
- **ctor** `squaredLength()`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `withFlagArg("nearest", "server.commands.npc.command.nearest.desc")`
- **ctor** `withFlagArg("cone", "server.commands.npc.command.preset.cone.desc")`
- **ctor** `withFlagArg("coneAll", "server.commands.npc.command.preset.cone_all.desc")`
- **ctor** `withFlagArg("sphere", "server.commands.npc.command.preset.sphere.desc")`
- **ctor** `withFlagArg("ray", "server.commands.npc.command.preset.ray.desc")`
- **ctor** `withFlagArg("nearest", "server.commands.npc.command.nearest.desc")`
- **ctor** `withFlagArg("cone", "server.commands.npc.command.preset.cone.desc")`
- **ctor** `withFlagArg("coneAll", "server.commands.npc.command.preset.cone_all.desc")`
- **ctor** `withFlagArg("sphere", "server.commands.npc.command.preset.sphere.desc")`
- **ctor** `withFlagArg("ray", "server.commands.npc.command.preset.ray.desc")`
- **ctor** `withFlagArg("nearest", "server.commands.npc.command.nearest.desc")`
- **ctor** `withFlagArg("cone", "server.commands.npc.command.preset.cone.desc")`
- **ctor** `withFlagArg("coneAll", "server.commands.npc.command.preset.cone_all.desc")`
- **ctor** `withFlagArg("sphere", "server.commands.npc.command.preset.sphere.desc")`
- **ctor** `withFlagArg("ray", "server.commands.npc.command.preset.ray.desc")`

