# server/npc/commands/NPCBlackboardCommand$ResourceViewsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ResourceViewsCommand.java`

## Types

### class `ResourceViewsCommand`

```java
public class ResourceViewsCommand extends AbstractWorldCommand /* */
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
- **ctor** `forEachView(ResourceView.class, entry -> count[0] = count[0] + 1)`
- **method** `public ResourceViewsCommand()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Resource views:\n")`
- **ctor** `super("resourceviews", "server.commands.npc.blackboard.resourceviews.desc")`
- **ctor** `translation("server.commands.npc.blackboard.resourceviews.title")`

