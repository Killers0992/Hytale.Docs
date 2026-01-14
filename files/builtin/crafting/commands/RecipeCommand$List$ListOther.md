# builtin/crafting/commands/RecipeCommand$List$ListOther.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/commands/RecipeCommand$List$ListOther.java`

## Types

### class `ListOther`

```java
class ListOther extends CommandBase /* */
```

#### Fields

- `Set<String> knownRecipes`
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
- **ctor** `get(context)`
- **ctor** `getKnownRecipes()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `ListOther()`
- **ctor** `super("server.commands.recipe.list.other.desc")`

