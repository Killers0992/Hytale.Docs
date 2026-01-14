# builtin/buildertools/commands/RotateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/RotateCommand.java`

## Types

### class `RotateCommand`

```java
public class RotateCommand extends AbstractCommandCollection /* */
```

#### Fields

- `int angle`
- `RequiredArg<Integer> angleArg`  
  _final_
- `Axis axis`
- `DefaultArg<Axis> axisArg`  
  _final_
- `boolean isSimple90Degree`
- `Message MESSAGE_BUILDER_TOOLS_ROTATE_ANGLE_USAGE`  
  _final_
- `float pitch`
- `RequiredArg<Float> pitchArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `float roll`
- `RequiredArg<Float> rollArg`  
  _final_
- `float yaw`
- `RequiredArg<Float> yawArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `floatValue()`
- **ctor** `floatValue()`
- **ctor** `get(context)`
- **ctor** `if(angle % 90 != 0)`
- **ctor** `if(isSimple90Degree && pitch == 0.0F && roll == 0.0F)`
- **ctor** `intValue()`
- **ctor** `RotateArbitraryVariant()`
- **ctor** `RotateAxisVariant()`
- **method** `public RotateCommand()`
- **ctor** `sendMessage(MESSAGE_BUILDER_TOOLS_ROTATE_ANGLE_USAGE)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("rotate", "server.commands.rotate.desc")`
- **ctor** `super("server.commands.rotate.axis.variant.desc")`
- **ctor** `super("server.commands.rotate.arbitrary.variant.desc")`
- **ctor** `translation("server.builderTools.rotate.angleUsage")`

### class `RotateAxisVariant`

```java
static class RotateAxisVariant extends AbstractPlayerCommand /* */
```

#### Fields

- `int angle`
- `RequiredArg<Integer> angleArg`  
  _final_
- `Axis axis`
- `DefaultArg<Axis> axisArg`  
  _final_
- `Message MESSAGE_BUILDER_TOOLS_ROTATE_ANGLE_USAGE`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `if(angle % 90 != 0)`
- **ctor** `intValue()`
- **ctor** `RotateAxisVariant()`
- **ctor** `sendMessage(MESSAGE_BUILDER_TOOLS_ROTATE_ANGLE_USAGE)`
- **ctor** `super("server.commands.rotate.axis.variant.desc")`
- **ctor** `translation("server.builderTools.rotate.angleUsage")`

### class `RotateArbitraryVariant`

```java
static class RotateArbitraryVariant extends AbstractPlayerCommand /* */
```

#### Fields

- `boolean isSimple90Degree`
- `float pitch`
- `RequiredArg<Float> pitchArg`  
  _final_
- `Player playerComponent`
- `float roll`
- `RequiredArg<Float> rollArg`  
  _final_
- `float yaw`
- `RequiredArg<Float> yawArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `floatValue()`
- **ctor** `floatValue()`
- **ctor** `if(isSimple90Degree && pitch == 0.0F && roll == 0.0F)`
- **ctor** `RotateArbitraryVariant()`
- **ctor** `super("server.commands.rotate.arbitrary.variant.desc")`

