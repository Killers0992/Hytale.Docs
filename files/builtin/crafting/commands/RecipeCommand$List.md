# builtin/crafting/commands/RecipeCommand$List.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/commands/RecipeCommand$List.java`

## Types

### class `List`

```java
class List extends AbstractPlayerCommand /* */
```

#### Fields

- `Set<String> knownRecipes`
- `Set<String> knownRecipes`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getKnownRecipes()`
- **ctor** `getKnownRecipes()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `List()`
- **ctor** `ListOther()`
- **ctor** `super("list", "server.commands.recipe.list.desc")`
- **ctor** `super("server.commands.recipe.list.other.desc")`

### class `ListOther`

```java
static class ListOther extends CommandBase /* */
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

