# builtin/hytalegenerator/framework/cartas/ImageCarta$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/cartas/ImageCarta$Builder.java`

## Types

### class `Builder`

```java
public class Builder
```

#### Fields

- `BufferedImage bufferedImage`  
  _private_
- `boolean bufferedImageCheck`  
  _private_
- `ImageCarta<R> instance`
- `return instance`
- `boolean noiseCheck`  
  _private_
- `TriDoubleFunction<Double> noiseX`  
  _private_
- `TriDoubleFunction<Double> noiseY`  
  _private_
- `R> rgbToTerrainMap`
- `return this`
- `return this`
- `return this`
- `int x`
- `int y`

#### Methods / Constructors

- **method** `Builder<R> addTerrainRgb(int rgb, @Nonnull R terrain)`  
  _public_
- **method** `ImageCarta<R> build()`  
  _public_
- **ctor** `for(int x = 0; x < instance.width; x++)`
- **ctor** `getHeight()`
- **ctor** `getRGB(x, y)`
- **ctor** `getWidth()`
- **method** `new IllegalStateException("incomplete builder")`
- **ctor** `requireNonNull(image)`
- **ctor** `requireNonNull(noiseX)`
- **ctor** `requireNonNull(noiseY)`
- **method** `Builder<R> withImage(BufferedImage image)`  
  _public_
- **method** `Builder<R> withNoiseFunctions(TriDoubleFunction<Double> noiseX, TriDoubleFunction<Double> noiseY)`  
  _public_

