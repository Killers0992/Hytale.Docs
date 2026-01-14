# server/npc/commands/NPCGiveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCGiveCommand.java`

## Types

### class `NPCGiveCommand`

```java
public class NPCGiveCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `Item item`
- `RequiredArg<Item> itemArg`  
  _final_
- `String itemName`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getId()`
- **method** `public GiveNothingCommand()`
- **method** `public NPCGiveCommand()`
- **ctor** `setArmor(npc, itemName)`
- **ctor** `setItemInHand(npc, itemName)`
- **ctor** `setItemInHand(npc, null)`
- **ctor** `super("give", "server.commands.npc.give.desc")`
- **ctor** `super("nothing", "server.commands.npc.give.nothing.desc")`

### class `GiveNothingCommand`

```java
static class GiveNothingCommand extends NPCWorldCommandBase /* */
```

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `public GiveNothingCommand()`
- **ctor** `setItemInHand(npc, null)`
- **ctor** `super("nothing", "server.commands.npc.give.nothing.desc")`

