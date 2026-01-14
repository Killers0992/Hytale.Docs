# server/core/command/commands/player/inventory/GiveCommand$GiveOtherCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/GiveCommand$GiveOtherCommand.java`

## Types

### class `GiveOtherCommand`

```java
class GiveOtherCommand extends CommandBase /* */
```

#### Fields

- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `Message itemNameMessage`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_GAVE`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_INSUFFICIENT_INV_SPACE`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_INVALID_METADATA`  
  _final_
- `BsonDocument metadata`
- `OptionalArg<String> metadataArg`  
  _final_
- `String metadataStr`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Integer quantity`
- `DefaultArg<Integer> quantityArg`  
  _final_
- `Ref<EntityStore> ref`
- `ItemStack remainder`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `ItemStackTransaction transaction`
- `World world`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getRemainder()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `GiveOtherCommand()`
- **ctor** `if(playerComponent == null)`
- **ctor** `parse(metadataStr)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("server.commands.give.other.desc")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.give.gave")`
- **ctor** `translation("server.commands.give.insufficientInvSpace")`
- **ctor** `translation("server.commands.give.invalidMetadata")`

