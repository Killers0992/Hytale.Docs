# builtin/crafting/commands/RecipeCommand$Learn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/commands/RecipeCommand$Learn.java`

## Types

### class `Learn`

```java
class Learn extends AbstractPlayerCommand /* */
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
- `Message itemMessage`
- `Message itemMessage`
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
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `Learn()`
- **ctor** `LearnOther()`
- **ctor** `super("learn", "server.commands.recipe.learn.desc")`
- **ctor** `super("server.commands.recipe.learn.other.desc")`

### class `LearnOther`

```java
static class LearnOther extends CommandBase /* */
```

#### Fields

- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `String itemId`
- `Message itemMessage`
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
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `LearnOther()`
- **ctor** `super("server.commands.recipe.learn.other.desc")`

