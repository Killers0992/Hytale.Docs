# builtin/crafting/commands/RecipeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/commands/RecipeCommand.java`

## Types

### class `RecipeCommand`

```java
public class RecipeCommand extends AbstractCommandCollection /* */
```

#### Fields

- `Item item`
- `Item item`
- `Item item`
- `Item item`
- `Item item`
- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `RequiredArg<Item> itemArg`  
  _final_
- `String itemId`
- `String itemId`
- `String itemId`
- `String itemId`
- `String itemId`
- `String itemId`
- `Message itemMessage`
- `Message itemMessage`
- `Message itemMessage`
- `Set<String> knownRecipes`
- `Set<String> knownRecipes`
- `Set<String> knownRecipes`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `Forget()`
- **ctor** `ForgetOther()`
- **ctor** `ForgetOther()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getKnownRecipes()`
- **ctor** `getKnownRecipes()`
- **ctor** `getKnownRecipes()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `Learn()`
- **ctor** `LearnOther()`
- **ctor** `LearnOther()`
- **ctor** `List()`
- **ctor** `ListOther()`
- **ctor** `ListOther()`
- **method** `public RecipeCommand()`
- **ctor** `super("recipe", "server.commands.recipe.desc")`
- **ctor** `super("learn", "server.commands.recipe.learn.desc")`
- **ctor** `super("server.commands.recipe.learn.other.desc")`
- **ctor** `super("server.commands.recipe.learn.other.desc")`
- **ctor** `super("forget", "server.commands.recipe.forget.desc")`
- **ctor** `super("server.commands.recipe.forget.other.desc")`
- **ctor** `super("server.commands.recipe.forget.other.desc")`
- **ctor** `super("list", "server.commands.recipe.list.desc")`
- **ctor** `super("server.commands.recipe.list.other.desc")`
- **ctor** `super("server.commands.recipe.list.other.desc")`

### class `Learn`

```java
static class Learn extends AbstractPlayerCommand /* */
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

- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `LearnOther()`
- **ctor** `super("server.commands.recipe.learn.other.desc")`

### class `LearnOther`

```java
static class LearnOther extends CommandBase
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

### class `Forget`

```java
static class Forget extends AbstractPlayerCommand /* */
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

- **ctor** `ForgetOther()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getId()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `super("server.commands.recipe.forget.other.desc")`

### class `ForgetOther`

```java
static class ForgetOther extends CommandBase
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

### class `List`

```java
static class List extends AbstractPlayerCommand /* */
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

- **ctor** `get(context)`
- **ctor** `getKnownRecipes()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `ListOther()`
- **ctor** `super("server.commands.recipe.list.other.desc")`

### class `ListOther`

```java
static class ListOther extends CommandBase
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

