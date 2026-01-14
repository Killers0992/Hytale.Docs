# builtin/crafting/commands/RecipeCommand$Forget$ForgetOther.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/commands/RecipeCommand$Forget$ForgetOther.java`

## Types

### class `ForgetOther`

```java
class ForgetOther extends CommandBase /* */
```

#### Fields

- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `String itemId`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `ForgetOther()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `super("server.commands.recipe.forget.other.desc")`

