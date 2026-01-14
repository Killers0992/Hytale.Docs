# builtin/buildertools/commands/EditLineCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/EditLineCommand.java`

## Types

### class `EditLineCommand`

```java
public class EditLineCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int baseX`
- `int baseY`
- `int baseZ`
- `int density`
- `DefaultArg<Integer> densityArg`  
  _final_
- `Vector3i end`
- `RequiredArg<RelativeVector3i> endArg`  
  _final_
- `int height`
- `DefaultArg<Integer> heightArg`  
  _final_
- `BlockPattern material`
- `RequiredArg<String> materialArg`  
  _final_
- `BrushOrigin origin`
- `DefaultArg<String> originArg`  
  _final_
- `Player playerComponent`
- `Vector3d playerPos`
- `BrushShape shape`
- `DefaultArg<String> shapeArg`  
  _final_
- `int spacing`
- `DefaultArg<Integer> spacingArg`  
  _final_
- `Vector3i start`
- `RequiredArg<RelativeVector3i> startArg`  
  _final_
- `TransformComponent transformComponent`
- `int wallThickness`
- `DefaultArg<Integer> wallThicknessArg`  
  _final_
- `int width`
- `DefaultArg<Integer> widthArg`  
  _final_

#### Methods / Constructors

- **method** `public EditLineCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `resolve(baseX, baseY, baseZ)`
- **ctor** `resolve(baseX, baseY, baseZ)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("editline", "server.commands.editline.desc")`
- **ctor** `withRequiredArg("start", "server.commands.editline.start.desc", ArgTypes.RELATIVE_VECTOR3I)`
- **ctor** `withRequiredArg("end", "server.commands.editline.end.desc", ArgTypes.RELATIVE_VECTOR3I)`

