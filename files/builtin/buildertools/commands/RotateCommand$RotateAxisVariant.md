# builtin/buildertools/commands/RotateCommand$RotateAxisVariant.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/RotateCommand$RotateAxisVariant.java`

## Types

### class `RotateAxisVariant`

```java
class RotateAxisVariant extends AbstractPlayerCommand /* */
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

