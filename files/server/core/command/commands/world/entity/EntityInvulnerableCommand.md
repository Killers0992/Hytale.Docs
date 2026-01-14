# server/core/command/commands/world/entity/EntityInvulnerableCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityInvulnerableCommand.java`

## Types

### class `EntityInvulnerableCommand`

```java
public class EntityInvulnerableCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `Ref<EntityStore> entity`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `boolean remove`
- `FlagArg removeFlag`  
  _final_

#### Methods / Constructors

- **method** `public EntityInvulnerableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = entities.iterator()`
- **ctor** `hasNext()`
- **ctor** `if(remove)`
- **ctor** `next()`
- **ctor** `provided(context)`
- **ctor** `super("invulnerable", "server.commands.entity.invulnerable.desc")`
- **ctor** `withFlagArg("remove", "server.commands.entity.invulnerable.remove.desc")`

