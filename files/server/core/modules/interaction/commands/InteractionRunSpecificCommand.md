# server/core/modules/interaction/commands/InteractionRunSpecificCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/commands/InteractionRunSpecificCommand.java`

## Types

### class `InteractionRunSpecificCommand`

```java
public class InteractionRunSpecificCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `InteractionChain chain`
- `EnumArgumentType<InteractionType> INTERACTION_TYPE_ARG_TYPE`  
  _final_
- `InteractionContext interactionContext`
- `InteractionManager interactionManager`
- `InteractionType interactionType`
- `RequiredArg<InteractionType> interactionTypeArg`  
  _final_
- `RootInteraction rootInteraction`
- `RequiredArg<RootInteraction> rootInteractionArg`  
  _final_

#### Methods / Constructors

- **method** `new EnumArgumentType("server.commands.parsing.argtype.interactiontype.name", InteractionType.class)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `initChain(interactionType, interactionContext, rootInteraction, false)`
- **method** `public InteractionRunSpecificCommand()`
- **ctor** `queueExecuteChain(chain)`
- **ctor** `super("specific", "server.commands.interaction.runSpecific.desc")`

