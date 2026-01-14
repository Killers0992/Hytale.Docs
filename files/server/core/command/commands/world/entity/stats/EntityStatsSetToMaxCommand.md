# server/core/command/commands/world/entity/stats/EntityStatsSetToMaxCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/stats/EntityStatsSetToMaxCommand.java`

## Types

### class `EntityStatsSetToMaxCommand`

```java
public class EntityStatsSetToMaxCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `int entityStatIndex`
- `EntityStatMap entityStatMap`
- `String entityStatName`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `EntityStatValue entityStatValue`
- `float newValueOfStat`

#### Methods / Constructors

- **method** `public EntityStatsSetToMaxCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `get(context)`
- **ctor** `get(entityStatIndex)`
- **ctor** `getIndex(entityStatName)`
- **ctor** `if(entityStatIndex == Integer.MIN_VALUE)`
- **ctor** `if(entityStatMap == null)`
- **ctor** `if(entityStatValue == null)`
- **method** `void setEntityStatMax(@Nonnull CommandContext context, @Nonnull List<Ref<EntityStore>> entities, @Nonnull String entityStatName, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `super("settomax", "server.commands.entity.stats.settomax.desc")`

