# builtin/crafting/commands/RecipeCommand$Forget.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/commands/RecipeCommand$Forget.java`

## Types

### class `Forget`

```java
class Forget extends AbstractPlayerCommand /* */
```

#### Fields

- `Item item`
- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `String itemId`
- `String itemId`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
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
- **ctor** `Forget()`
- **ctor** `ForgetOther()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `super("forget", "server.commands.recipe.forget.desc")`
- **ctor** `super("server.commands.recipe.forget.other.desc")`

### class `ForgetOther`

```java
static class ForgetOther extends CommandBase /* */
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

