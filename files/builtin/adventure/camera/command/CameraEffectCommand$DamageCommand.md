# builtin/adventure/camera/command/CameraEffectCommand$DamageCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/command/CameraEffectCommand$DamageCommand.java`

## Types

### class `DamageCommand`

```java
public class DamageCommand extends AbstractTargetPlayerCommand /* */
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

