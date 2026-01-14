# server/npc/sensorinfo/PositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/sensorinfo/PositionProvider.java`

## Types

### class `PositionProvider`

```java
public class PositionProvider extends InfoProviderBase /* */ implements IPositionProvider /* */ implements IPositionProvider /* */
```

#### Fields

- `return false`
- `boolean isValid`  
  _protected_
- `return null`
- `return null`
- `return null`
- `return ref`
- `return this`
- `TransformComponent transformComponent`
- `return true`
- `double x`  
  _protected_
- `double y`  
  _protected_
- `double z`  
  _protected_

#### Methods / Constructors

- **ctor** `assign(this.x, this.y, this.z)`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **method** `IPositionProvider getPositionProvider()`  
  _public_
- **method** `Ref<EntityStore> getTarget()`  
  _public_
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `boolean hasPosition()`  
  _public_
- **method** `public PositionProvider()`
- **method** `public PositionProvider(ParameterProvider parameterProvider)`
- **method** `public PositionProvider(ParameterProvider parameterProvider, ExtraInfoProvider... providers)`
- **method** `boolean providePosition(@Nonnull Vector3d result)`  
  _public_
- **method** `Ref<EntityStore> setTarget(@Nullable Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void setTarget(@Nonnull Vector3d pos)`  
  _public_
- **ctor** `setTarget(pos.x, pos.y, pos.z)`
- **method** `void setTarget(double x, double y, double z)`  
  _public_
- **ctor** `super(parameterProvider)`
- **ctor** `super(parameterProvider, providers)`

