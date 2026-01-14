# server/core/universe/world/chunk/BlockRotationUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/BlockRotationUtil.java`

## Types

### class `BlockRotationUtil`

```java
public class BlockRotationUtil
```

#### Fields

- `return null`
- `boolean preventPitchRotation`
- `return rotationPair`
- `Rotation rotationPitch`
- `Rotation rotationRoll`
- `Rotation rotationYaw`

#### Methods / Constructors

- **ctor** `flipYaw(rotationYaw, axis)`
- **method** `return get(rotationYaw, rotationPitch, rotationRoll, axis, Rotation.OneEighty, variantRotation, preventPitchRotation)`
- **method** `RotationTuple get(@Nonnull Rotation rotationYaw, @Nonnull Rotation rotationPitch, @Nonnull Rotation rotationRoll, @Nonnull Axis axis, Rotation rotation, @Nonnull VariantRotation variantRotation, boolean preventPitchRotation)`  
  _static_
- **method** `RotationTuple getFlipped(@Nonnull RotationTuple blockRotation, @Nullable BlockFlipType flipType, @Nonnull Axis axis, @Nonnull VariantRotation variantRotation)`  
  _static_
- **method** `int getFlippedFiller(int filler, @Nonnull Axis axis)`  
  _static_
- **method** `RotationTuple getRotated(@Nonnull RotationTuple blockRotation, @Nonnull Axis axis, Rotation rotation, @Nonnull VariantRotation variantRotation)`  
  _static_
- **method** `return getRotatedFiller(filler, axis, Rotation.OneEighty)`
- **method** `int getRotatedFiller(int filler, @Nonnull Axis axis, Rotation rotation)`  
  _static_
- **ctor** `if(flipType != null)`
- **ctor** `if(preventPitchRotation)`
- **method** `new MatchException(null, null)`
- **ctor** `pitch()`
- **ctor** `roll()`
- **ctor** `rotateZ(filler)`
- **ctor** `switch(axis)`
- **ctor** `switch(axis)`
- **ctor** `verify(rotateX)`
- **ctor** `verify(rotateZ)`
- **ctor** `yaw()`

