# server/core/command/commands/world/entity/EntityEffectCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityEffectCommand.java`

## Types

### class `EntityEffectCommand`

```java
public class EntityEffectCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `float duration`
- `DefaultArg<Float> durationArg`  
  _final_
- `RequiredArg<EntityEffect> effectArg`  
  _final_
- `EffectControllerComponent effectControllerComponent`
- `EntityEffect entityEffect`
- `Ref<EntityStore> entityRef`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`

#### Methods / Constructors

- **method** `public EntityEffectCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = entities.iterator()`
- **ctor** `get(context)`
- **ctor** `hasNext()`
- **ctor** `next()`
- **ctor** `super("effect", "server.commands.entity.effect.desc")`

