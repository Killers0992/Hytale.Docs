# builtin/adventure/camera/command/CameraEffectCommand$DebugCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/command/CameraEffectCommand$DebugCommand.java`

## Types

### class `DebugCommand`

```java
public class DebugCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `CameraEffect cameraEffect`
- `RequiredArg<CameraEffect> effectArg`  
  _final_
- `float intensity`
- `RequiredArg<Float> intensityArg`  
  _final_
- `String MESSAGE_SUCCESS`  
  _final_
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **method** `public DebugCommand()`
- **method** `void execute(@NonNullDecl CommandContext context, @NullableDecl Ref<EntityStore> sourceRef, @NonNullDecl Ref<EntityStore> ref, @NonNullDecl PlayerRef playerRef, @NonNullDecl World world, @NonNullDecl Store<EntityStore> store)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `super("debug", "server.commands.camshake.debug.desc")`
- **ctor** `withRequiredArg("effect", "server.commands.camshake.effect.desc", CameraEffectCommand.CAMERA_EFFECT_ARGUMENT_TYPE)`

