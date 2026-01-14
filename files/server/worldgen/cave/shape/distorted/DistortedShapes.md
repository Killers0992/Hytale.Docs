# server/worldgen/cave/shape/distorted/DistortedShapes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/distorted/DistortedShapes.java`

## Types

### class `DistortedShapes`

```java
final class DistortedShapes
```

#### Fields

- `DistortedShape.Factory CYLINDER`  
  _final_
- `DistortedShape.Factory ELLIPSE`  
  _final_
- `DistortedShape.Factory factory`
- `return factory`
- `DistortedShape.Factory PIPE`  
  _final_
- `return PIPE`
- `DistortedShape.Factory> SHAPES`

#### Methods / Constructors

- **ctor** `Factory()`
- **ctor** `Factory()`
- **ctor** `Factory()`
- **method** `void forEach(BiConsumer<String, DistortedShape.Factory> consumer)`  
  _static_
- **ctor** `forEach(consumer)`
- **ctor** `forEach(consumer)`
- **ctor** `forEach(consumer)`
- **method** `void forEachName(Consumer<String> consumer)`  
  _static_
- **method** `void forEachShape(Consumer<DistortedShape.Factory> consumer)`  
  _static_
- **ctor** `get(name)`
- **ctor** `get(name)`
- **method** `DistortedShape.Factory getByName(String name)`  
  _static_
- **method** `DistortedShape.Factory getDefault()`  
  _static_
- **method** `return getDefault()`
- **method** `DistortedShape.Factory getOrDefault(String name)`  
  _static_
- **ctor** `if(factory == null)`
- **ctor** `putIfAbsent(name, factory)`
- **method** `void register(String name, DistortedShape.Factory factory)`  
  _static_

