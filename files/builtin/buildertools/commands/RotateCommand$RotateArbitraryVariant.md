# builtin/buildertools/commands/RotateCommand$RotateArbitraryVariant.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/RotateCommand$RotateArbitraryVariant.java`

## Types

### class `RotateArbitraryVariant`

```java
class RotateArbitraryVariant extends AbstractPlayerCommand /* */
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

