# builtin/buildertools/commands/ExtendFaceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ExtendFaceCommand.java`

## Types

### class `ExtendFaceCommand`

```java
public class ExtendFaceCommand extends AbstractCommandCollection /* */
```

#### Fields

- `RequiredArg<String> blockTypeArg`  
  _final_
- `RequiredArg<String> blockTypeArg`  
  _final_
- `int index`
- `int index`
- `String key`
- `String key`
- `Vector3i max`
- `Vector3i min`
- `int normalX`
- `int normalX`
- `RequiredArg<Integer> normalXArg`  
  _final_
- `RequiredArg<Integer> normalXArg`  
  _final_
- `int normalY`
- `int normalY`
- `RequiredArg<Integer> normalYArg`  
  _final_
- `RequiredArg<Integer> normalYArg`  
  _final_
- `int normalZ`
- `int normalZ`
- `RequiredArg<Integer> normalZArg`  
  _final_
- `RequiredArg<Integer> normalZArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `int shapeRange`
- `int shapeRange`
- `RequiredArg<Integer> shapeRangeArg`  
  _final_
- `RequiredArg<Integer> shapeRangeArg`  
  _final_
- `int toolParam`
- `int toolParam`
- `RequiredArg<Integer> toolParamArg`  
  _final_
- `RequiredArg<Integer> toolParamArg`  
  _final_
- `int x`
- `int x`
- `RequiredArg<Integer> xArg`  
  _final_
- `RequiredArg<Integer> xArg`  
  _final_
- `int xMax`
- `RequiredArg<Integer> xMaxArg`  
  _final_
- `int xMin`
- `RequiredArg<Integer> xMinArg`  
  _final_
- `int y`
- `int y`
- `RequiredArg<Integer> yArg`  
  _final_
- `RequiredArg<Integer> yArg`  
  _final_
- `int yMax`
- `RequiredArg<Integer> yMaxArg`  
  _final_
- `int yMin`
- `RequiredArg<Integer> yMinArg`  
  _final_
- `int z`
- `int z`
- `RequiredArg<Integer> zArg`  
  _final_
- `RequiredArg<Integer> zArg`  
  _final_
- `int zMax`
- `RequiredArg<Integer> zMaxArg`  
  _final_
- `int zMin`
- `RequiredArg<Integer> zMinArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public ExtendFaceBasicCommand()`
- **method** `public ExtendFaceCommand()`
- **method** `public ExtendFaceWithRegionCommand()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("extendface", "server.commands.extendface.desc")`
- **ctor** `super("server.commands.extendface.desc")`
- **ctor** `super("server.commands.extendface.desc")`
- **method** `new Vector3i(xMin, yMin, zMin)`
- **method** `new Vector3i(xMax, yMax, zMax)`

### class `ExtendFaceBasicCommand`

```java
static class ExtendFaceBasicCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<String> blockTypeArg`  
  _final_
- `int index`
- `String key`
- `int normalX`
- `RequiredArg<Integer> normalXArg`  
  _final_
- `int normalY`
- `RequiredArg<Integer> normalYArg`  
  _final_
- `int normalZ`
- `RequiredArg<Integer> normalZArg`  
  _final_
- `Player playerComponent`
- `int shapeRange`
- `RequiredArg<Integer> shapeRangeArg`  
  _final_
- `int toolParam`
- `RequiredArg<Integer> toolParamArg`  
  _final_
- `int x`
- `RequiredArg<Integer> xArg`  
  _final_
- `int y`
- `RequiredArg<Integer> yArg`  
  _final_
- `int z`
- `RequiredArg<Integer> zArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public ExtendFaceBasicCommand()`
- **ctor** `get(context)`
- **ctor** `getIndex(key)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `super("server.commands.extendface.desc")`

### class `ExtendFaceWithRegionCommand`

```java
static class ExtendFaceWithRegionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<String> blockTypeArg`  
  _final_
- `int index`
- `String key`
- `Vector3i max`
- `Vector3i min`
- `int normalX`
- `RequiredArg<Integer> normalXArg`  
  _final_
- `int normalY`
- `RequiredArg<Integer> normalYArg`  
  _final_
- `int normalZ`
- `RequiredArg<Integer> normalZArg`  
  _final_
- `Player playerComponent`
- `int shapeRange`
- `RequiredArg<Integer> shapeRangeArg`  
  _final_
- `int toolParam`
- `RequiredArg<Integer> toolParamArg`  
  _final_
- `int x`
- `RequiredArg<Integer> xArg`  
  _final_
- `int xMax`
- `RequiredArg<Integer> xMaxArg`  
  _final_
- `int xMin`
- `RequiredArg<Integer> xMinArg`  
  _final_
- `int y`
- `RequiredArg<Integer> yArg`  
  _final_
- `int yMax`
- `RequiredArg<Integer> yMaxArg`  
  _final_
- `int yMin`
- `RequiredArg<Integer> yMinArg`  
  _final_
- `int z`
- `RequiredArg<Integer> zArg`  
  _final_
- `int zMax`
- `RequiredArg<Integer> zMaxArg`  
  _final_
- `int zMin`
- `RequiredArg<Integer> zMinArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public ExtendFaceWithRegionCommand()`
- **ctor** `get(context)`
- **ctor** `getIndex(key)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `super("server.commands.extendface.desc")`
- **method** `new Vector3i(xMin, yMin, zMin)`
- **method** `new Vector3i(xMax, yMax, zMax)`

