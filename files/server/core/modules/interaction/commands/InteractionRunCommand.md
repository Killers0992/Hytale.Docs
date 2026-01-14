# server/core/modules/interaction/commands/InteractionRunCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/commands/InteractionRunCommand.java`

## Types

### class `InteractionRunCommand`

```java
public class InteractionRunCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `InteractionChain chain`
- `EnumArgumentType<InteractionType> INTERACTION_TYPE_ARG_TYPE`  
  _final_
- `RootInteraction interactionAsset`
- `InteractionContext interactionContext`
- `InteractionManager interactionManagerComponent`
- `InteractionType interactionType`
- `RequiredArg<InteractionType> interactionTypeArg`  
  _final_
- `String root`

#### Methods / Constructors

- **method** `new EnumArgumentType("server.commands.parsing.argtype.interactiontype.name", InteractionType.class)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAsset(root)`
- **ctor** `getRootInteractionId(interactionType)`
- **ctor** `if(root == null)`
- **ctor** `if(interactionAsset == null)`
- **ctor** `initChain(interactionType, interactionContext, interactionAsset, false)`
- **method** `public InteractionRunCommand()`
- **ctor** `queueExecuteChain(chain)`
- **ctor** `super("run", "server.commands.interaction.run.desc")`

