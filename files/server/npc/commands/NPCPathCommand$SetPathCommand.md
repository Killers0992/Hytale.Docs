# server/npc/commands/NPCPathCommand$SetPathCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCPathCommand$SetPathCommand.java`

## Types

### class `SetPathCommand`

```java
public class SetPathCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `double distance`
- `HeadRotation headRotationComponent`
- `int index`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `return instructions`
- `RequiredArg<String> instructionsArg`  
  _final_
- `String instructionsString`
- `return null`
- `return null`
- `String[] parts`
- `float rotation`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `catch(NumberFormatException e)`
- **ctor** `catch(IndexOutOfBoundsException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `if(instructions == null)`
- **ctor** `parseDouble(parts[index++])`
- **ctor** `parseInstructions(context, instructionsString)`
- **method** `ArrayDeque<RelativeWaypointDefinition> parseInstructions(@Nonnull CommandContext context, @Nonnull String str)`  
  _private_
- **method** `public SetPathCommand()`
- **ctor** `split(",")`
- **ctor** `super("", "server.commands.npc.path.desc")`
- **ctor** `while(index < parts.length)`

