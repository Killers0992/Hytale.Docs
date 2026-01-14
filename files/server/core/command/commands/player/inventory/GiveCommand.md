# server/core/command/commands/player/inventory/GiveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/GiveCommand.java`

## Types

### class `GiveCommand`

```java
public class GiveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Item item`
- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `Message itemNameMessage`
- `Message itemNameMessage`
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_GAVE`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_INSUFFICIENT_INV_SPACE`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_INSUFFICIENT_INV_SPACE`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_INVALID_METADATA`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_INVALID_METADATA`  
  _final_
- `Message MESSAGE_COMMANDS_GIVE_RECEIVED`  
  _final_
- `BsonDocument metadata`
- `BsonDocument metadata`
- `OptionalArg<String> metadataArg`  
  _final_
- `OptionalArg<String> metadataArg`  
  _final_
- `String metadataStr`
- `String metadataStr`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Integer quantity`
- `Integer quantity`
- `DefaultArg<Integer> quantityArg`  
  _final_
- `DefaultArg<Integer> quantityArg`  
  _final_
- `Ref<EntityStore> ref`
- `ItemStack remainder`
- `ItemStack remainder`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `ItemStackTransaction transaction`
- `ItemStackTransaction transaction`
- `World world`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getRemainder()`
- **ctor** `getRemainder()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `public GiveCommand()`
- **ctor** `GiveOtherCommand()`
- **ctor** `if(playerComponent == null)`
- **ctor** `parse(metadataStr)`
- **ctor** `parse(metadataStr)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_NOT_IN_WORLD)`
- **ctor** `super("give", "server.commands.give.desc")`
- **ctor** `super("server.commands.give.other.desc")`
- **ctor** `translation("server.commands.give.received")`
- **ctor** `translation("server.commands.give.insufficientInvSpace")`
- **ctor** `translation("server.commands.give.invalidMetadata")`
- **ctor** `translation("server.commands.errors.playerNotInWorld")`
- **ctor** `translation("server.commands.give.gave")`
- **ctor** `translation("server.commands.give.insufficientInvSpace")`
- **ctor** `translation("server.commands.give.invalidMetadata")`

### class `GiveOtherCommand`

```java
static class GiveOtherCommand extends CommandBase /* */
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

