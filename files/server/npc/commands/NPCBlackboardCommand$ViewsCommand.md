# server/npc/commands/NPCBlackboardCommand$ViewsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ViewsCommand.java`

## Types

### class `ViewsCommand`

```java
public class ViewsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Blackboard blackboard`
- `int[] count`
- `Message msg`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append(" Views:\n")`
- **ctor** `append('\n')`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `forEachView(BlockTypeView.class, entry -> count[0] = count[0] + 1)`
- **ctor** `insert("\n")`
- **ctor** `insert("\n")`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Blackboard views:\n")`
- **ctor** `super("views", "server.commands.npc.blackboard.views.desc")`
- **ctor** `translation("server.commands.npc.blackboard.views.title")`
- **method** `public ViewsCommand()`

