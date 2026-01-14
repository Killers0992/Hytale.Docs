# server/core/command/commands/world/entity/EntityIntangibleCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityIntangibleCommand.java`

## Types

### class `EntityIntangibleCommand`

```java
public class EntityIntangibleCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `Ref<EntityStore> entity`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `boolean remove`
- `FlagArg removeFlag`  
  _final_

#### Methods / Constructors

- **method** `public EntityIntangibleCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = entities.iterator()`
- **ctor** `hasNext()`
- **ctor** `if(remove)`
- **ctor** `next()`
- **ctor** `provided(context)`
- **ctor** `super("intangible", "server.commands.entity.intangible.desc")`
- **ctor** `withFlagArg("remove", "server.commands.entity.intangible.remove.desc")`

