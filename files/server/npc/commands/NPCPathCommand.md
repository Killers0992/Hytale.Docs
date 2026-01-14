# server/npc/commands/NPCPathCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCPathCommand.java`

## Types

### class `NPCPathCommand`

```java
public class NPCPathCommand extends AbstractCommandCollection /* */
```

#### Fields

- `float angle`
- `double distance`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `HeadRotation headRotationComponent`
- `int i`
- `int index`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `return instructions`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `RequiredArg<String> instructionsArg`  
  _final_
- `String instructionsString`
- `double length`
- `OptionalArg<Double> lengthArg`  
  _final_
- `return null`
- `return null`
- `String[] parts`
- `Vector3d position`
- `float rotation`
- `Integer sides`
- `RequiredArg<Integer> sidesArg`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `catch(NumberFormatException e)`
- **ctor** `catch(IndexOutOfBoundsException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(int i = 0; i < sides.intValue()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `if(instructions == null)`
- **ctor** `intValue()`
- **method** `public NPCPathCommand()`
- **ctor** `parseDouble(parts[index++])`
- **ctor** `parseInstructions(context, instructionsString)`
- **method** `ArrayDeque<RelativeWaypointDefinition> parseInstructions(@Nonnull CommandContext context, @Nonnull String str)`  
  _private_
- **method** `public PolygonPathCommand()`
- **method** `public SetPathCommand()`
- **ctor** `split(",")`
- **ctor** `super("path", "server.commands.npc.path.desc")`
- **ctor** `super("", "server.commands.npc.path.desc")`
- **ctor** `super("polygon", "server.commands.npc.path.polygon.desc")`
- **ctor** `while(index < parts.length)`

### class `SetPathCommand`

```java
static class SetPathCommand extends NPCWorldCommandBase /* */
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

### class `PolygonPathCommand`

```java
static class PolygonPathCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `float angle`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `int i`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `double length`
- `OptionalArg<Double> lengthArg`  
  _final_
- `Vector3d position`
- `Integer sides`
- `RequiredArg<Integer> sidesArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(int i = 0; i < sides.intValue()`
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `intValue()`
- **method** `public PolygonPathCommand()`
- **ctor** `super("polygon", "server.commands.npc.path.polygon.desc")`

