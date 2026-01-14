# server/core/modules/item/commands/SpawnItemCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/item/commands/SpawnItemCommand.java`

## Types

### class `SpawnItemCommand`

```java
public class SpawnItemCommand extends AbstractPlayerCommand
```

#### Fields

- `int count`
- `< count`
- `OptionalArg<Integer> countArg`  
  _final_
- `float force`
- `DefaultArg<Float> forceArg`  
  _final_
- `int i`
- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `ItemComponent itemEntityComponent`
- `Holder<EntityStore> itemEntityHolder`
- `String itemId`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `ModelComponent modelComponent`
- `Model playerModel`
- `Vector3d playerPosition`
- `int quantity`
- `DefaultArg<Integer> quantityArg`  
  _final_
- `ThreadLocalRandom random`
- `Vector3d throwPosition`
- `float throwSpeed`
- `int totalQuantity`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "n" })`
- **ctor** `addAliases(new String[] { "x" })`
- **ctor** `addEntity(itemEntityHolder, AddReason.SPAWN)`
- **ctor** `clone()`
- **ctor** `current()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `if(transformComponent == null || modelComponent == null)`
- **ctor** `if(itemEntityComponent != null)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `setPickupDelay(1.5F)`
- **method** `public SpawnItemCommand()`
- **ctor** `super("spawnitem", "server.commands.spawnitem.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`

