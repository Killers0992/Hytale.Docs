# server/core/command/commands/player/inventory/GiveArmorCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/inventory/GiveArmorCommand.java`

## Types

### class `GiveArmorCommand`

```java
public class GiveArmorCommand extends AbstractAsyncCommand
```

#### Fields

- `List<ItemStack> armor`
- `ItemContainer armorInventory`
- `CompletableFuture<Void> future`
- `ObjectArrayList<CompletableFuture<Void>> futures`
- `Message MESSAGE_COMMANDS_GIVEARMOR_SUCCESS`  
  _final_
- `List<Ref<EntityStore>>> object2ObjectOpenHashMap`
- `ObjectArrayList<Ref> objectArrayList`
- `PlayerRef player`
- `OptionalArg<String> playerArg`  
  _final_
- `String playerInput`
- `String PREFIX`  
  _final_
- `String searchString`
- `RequiredArg<String> searchStringArg`  
  _final_
- `FlagArg setFlag`  
  _final_
- `boolean shouldClear`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Player targetPlayerComponent`
- `Collection<Ref<EntityStore>> targets`
- `World world`
- `World world`
- `List<Ref<EntityStore>> worldPlayers`

#### Methods / Constructors

- **ctor** `add(targetRef)`
- **ctor** `add(future)`
- **ctor** `addItemStacks(armor)`
- **ctor** `clear()`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(Ref<EntityStore> targetRef : targets)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getArmor()`
- **ctor** `getKey()`
- **ctor** `getPlayer(playerInput, NameMatching.DEFAULT)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getValue()`
- **ctor** `getWorld()`
- **method** `public GiveArmorCommand()`
- **ctor** `if(player == null)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `provided(context)`
- **ctor** `super("armor", "server.commands.givearmor.desc")`
- **ctor** `translation("server.commands.givearmor.success")`
- **ctor** `withFlagArg("set", "server.commands.givearmor.set.desc")`

