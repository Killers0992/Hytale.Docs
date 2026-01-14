# server/core/command/system/basecommands/AbstractTargetEntityCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractTargetEntityCommand.java`

## Types

### class `AbstractTargetEntityCommand`

```java
abstract class AbstractTargetEntityCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `ObjectList<Ref<EntityStore>> entitiesToOperateOn`
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Ref<EntityStore> entityRef`
- `EntityStore> entitySpatialResource`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_
- `ObjectArrayList objectArrayList`
- `OptionalArg<PlayerRef> playerArg`  
  _final_
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> playerRef`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `double radius`
- `OptionalArg<Double> radiusArg`  
  _final_
- `Ref<EntityStore> ref`
- `ObjectList<Ref<EntityStore>> results`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `Ref<EntityStore> targetRef`
- `TransformComponent transformComponent`
- `World world`
- `OptionalArg<World> worldArg`  
  _final_

#### Methods / Constructors

- **method** `public AbstractTargetEntityCommand(@Nonnull String name, @Nonnull String description)`
- **method** `public AbstractTargetEntityCommand(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public AbstractTargetEntityCommand(@Nonnull String description)`
- **ctor** `addAll(results)`
- **ctor** `addAll(results)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `doubleValue()`
- **ctor** `execute(context, entitiesToOperateOn, world, store)`
- **method** `void execute(@Nonnull CommandContext paramCommandContext, @Nonnull ObjectList<Ref<EntityStore>> paramObjectList, @Nonnull World paramWorld, @Nonnull Store<EntityStore> paramStore)`  
  _abstract_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `if(transformComponent == null)`
- **ctor** `if(entityRef == null)`
- **method** `new ObjectArrayList()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `singleton(targetRef)`
- **ctor** `singleton(entityRef)`
- **ctor** `singleton(entityRef)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

