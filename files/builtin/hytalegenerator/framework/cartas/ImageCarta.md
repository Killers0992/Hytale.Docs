# builtin/hytalegenerator/framework/cartas/ImageCarta.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/cartas/ImageCarta.java`

## Types

### class `ImageCarta`

```java
public class ImageCarta extends TriCarta<R> /* */
```

#### Fields

- `List<R> allPossibleValues`  
  _private_
- `BufferedImage bufferedImage`  
  _private_
- `boolean bufferedImageCheck`  
  _private_
- `TriDoubleFunction<Double> functionX`  
  _private_
- `TriDoubleFunction<Double> functionY`  
  _private_
- `int height`  
  _private_
- `ImageCarta<R> instance`
- `return instance`
- `boolean noiseCheck`  
  _private_
- `TriDoubleFunction<Double> noiseX`  
  _private_
- `TriDoubleFunction<Double> noiseY`  
  _private_
- `return null`
- `int rgb`
- `int rgb`
- `return rgb`
- `int[] rgbArray`  
  _private_
- `R> rgbToTerrainMap`
- `R> rgbToTerrainMap`
- `int sampleX`
- `int sampleY`
- `return this`
- `return this`
- `return this`
- `int width`  
  _private_
- `int x`
- `int y`

#### Methods / Constructors

- **method** `Builder<R> addTerrainRgb(int rgb, @Nonnull R terrain)`  
  _public_
- **method** `List<R> allPossibleValues()`  
  _public_
- **method** `R apply(int x, int y, int z, @Nonnull WorkerIndexer.Id tHreadId)`  
  _public_
- **method** `int blueFromRgb(int rgb)`  
  _static_
- **method** `ImageCarta<R> build()`  
  _public_
- **method** `int coloursToRgb(int red, int green, int blue)`  
  _static_
- **ctor** `for(int x = 0; x < instance.width; x++)`
- **ctor** `getHeight()`
- **ctor** `getRGB(x, y)`
- **ctor** `getWidth()`
- **method** `int greenFromRgb(int rgb)`  
  _static_
- **method** `new IllegalStateException("incomplete builder")`
- **ctor** `min(sampleX, this.width - 1)`
- **ctor** `min(sampleY, this.height - 1)`
- **method** `int redFromRgb(int rgb)`  
  _static_
- **ctor** `requireNonNull(image)`
- **ctor** `requireNonNull(noiseX)`
- **ctor** `requireNonNull(noiseY)`
- **method** `String toString()`  
  _public_
- **method** `Builder<R> withImage(BufferedImage image)`  
  _public_
- **method** `Builder<R> withNoiseFunctions(TriDoubleFunction<Double> noiseX, TriDoubleFunction<Double> noiseY)`  
  _public_

### class `Builder`

```java
static class Builder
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

