# builtin/adventure/camera/command/CameraEffectCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/command/CameraEffectCommand.java`

## Types

### class `CameraEffectCommand`

```java
public class CameraEffectCommand extends AbstractCommandCollection /* */
```

#### Fields

- `ArgumentType<CameraEffect> CAMERA_EFFECT_ARGUMENT_TYPE`  
  _final_
- `CameraEffect cameraEffect`
- `String cameraEffectId`
- `RequiredArg<DamageCause> causeArg`  
  _final_
- `ArgumentType<DamageCause> DAMAGE_CAUSE_ARGUMENT_TYPE`  
  _final_
- `float damageAmount`
- `RequiredArg<Float> damageArg`  
  _final_
- `DamageCause damageCause`
- `Damage.CameraEffect damageEffect`
- `Damage damageEvent`
- `Damage.CommandSource damageSource`
- `OptionalArg<CameraEffect> effectArg`  
  _final_
- `RequiredArg<CameraEffect> effectArg`  
  _final_
- `float intensity`
- `RequiredArg<Float> intensityArg`  
  _final_
- `String MESSAGE_SUCCESS`  
  _final_
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **method** `new AssetArgumentType("CameraEffect", CameraEffect.class, "")`
- **method** `new AssetArgumentType("DamageCause", DamageCause.class, "")`
- **method** `public CameraEffectCommand()`
- **method** `public DamageCommand()`
- **method** `public DebugCommand()`
- **method** `void execute(@NonNullDecl CommandContext context, @NullableDecl Ref<EntityStore> sourceRef, @NonNullDecl Ref<EntityStore> ref, @NonNullDecl PlayerRef playerRef, @NonNullDecl World world, @NonNullDecl Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@NonNullDecl CommandContext context, @NullableDecl Ref<EntityStore> sourceRef, @NonNullDecl Ref<EntityStore> ref, @NonNullDecl PlayerRef playerRef, @NonNullDecl World world, @NonNullDecl Store<EntityStore> store)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `floatValue()`
- **ctor** `getId()`
- **ctor** `putMetaObject(Damage.CAMERA_EFFECT, damageEffect)`
- **ctor** `super("camshake", "server.commands.camshake.desc")`
- **ctor** `super("damage", "server.commands.camshake.damage.desc")`
- **ctor** `super("debug", "server.commands.camshake.debug.desc")`
- **ctor** `withOptionalArg("effect", "server.commands.camshake.effect.desc", CameraEffectCommand.CAMERA_EFFECT_ARGUMENT_TYPE)`
- **ctor** `withRequiredArg("cause", "server.commands.camshake.damage.cause.desc", DAMAGE_CAUSE_ARGUMENT_TYPE)`
- **ctor** `withRequiredArg("effect", "server.commands.camshake.effect.desc", CameraEffectCommand.CAMERA_EFFECT_ARGUMENT_TYPE)`

### class `DamageCommand`

```java
static class DamageCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String cameraEffectId`
- `RequiredArg<DamageCause> causeArg`  
  _final_
- `ArgumentType<DamageCause> DAMAGE_CAUSE_ARGUMENT_TYPE`  
  _final_
- `float damageAmount`
- `RequiredArg<Float> damageArg`  
  _final_
- `DamageCause damageCause`
- `Damage.CameraEffect damageEffect`
- `Damage damageEvent`
- `Damage.CommandSource damageSource`
- `OptionalArg<CameraEffect> effectArg`  
  _final_

#### Methods / Constructors

- **method** `new AssetArgumentType("DamageCause", DamageCause.class, "")`
- **method** `public DamageCommand()`
- **method** `void execute(@NonNullDecl CommandContext context, @NullableDecl Ref<EntityStore> sourceRef, @NonNullDecl Ref<EntityStore> ref, @NonNullDecl PlayerRef playerRef, @NonNullDecl World world, @NonNullDecl Store<EntityStore> store)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `getId()`
- **ctor** `putMetaObject(Damage.CAMERA_EFFECT, damageEffect)`
- **ctor** `super("damage", "server.commands.camshake.damage.desc")`
- **ctor** `withOptionalArg("effect", "server.commands.camshake.effect.desc", CameraEffectCommand.CAMERA_EFFECT_ARGUMENT_TYPE)`
- **ctor** `withRequiredArg("cause", "server.commands.camshake.damage.cause.desc", DAMAGE_CAUSE_ARGUMENT_TYPE)`

### class `DebugCommand`

```java
static class DebugCommand extends AbstractTargetPlayerCommand /* */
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

