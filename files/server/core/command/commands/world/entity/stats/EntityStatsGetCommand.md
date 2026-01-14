# server/core/command/commands/world/entity/stats/EntityStatsGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/stats/EntityStatsGetCommand.java`

## Types

### class `EntityStatsGetCommand`

```java
public class EntityStatsGetCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `String entityStat`
- `int entityStatIndex`
- `EntityStatMap entityStatMapComponent`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `EntityStatValue value`

#### Methods / Constructors

- **method** `public EntityStatsGetCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `get(context)`
- **ctor** `get(entityStatIndex)`
- **method** `void getEntityStat(@Nonnull CommandContext context, @Nonnull List<Ref<EntityStore>> entities, @Nonnull String entityStat, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `getIndex(entityStat)`
- **ctor** `if(entityStatIndex == Integer.MIN_VALUE)`
- **ctor** `if(entityStatMapComponent == null)`
- **ctor** `if(value == null)`
- **ctor** `super("get", "server.commands.entity.stats.get.desc")`

