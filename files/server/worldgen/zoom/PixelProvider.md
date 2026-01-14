# server/worldgen/zoom/PixelProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zoom/PixelProvider.java`

## Types

### class `PixelProvider`

```java
public class PixelProvider
```

#### Fields

- `int height`  
  _final_
- `int[] pixels`  
  _final_
- `int width`  
  _final_
- `int x`
- `int y`

#### Methods / Constructors

- **method** `int arrIndex(int x, int y)`  
  _protected_
- **method** `PixelProvider copy()`  
  _public_
- **ctor** `copyOf(other.pixels, other.pixels.length)`
- **ctor** `for(int x = 0; x < image.getWidth()`
- **ctor** `for(int y = 0; y < image.getHeight()`
- **ctor** `getHeight()`
- **method** `int getHeight()`  
  _public_
- **method** `int getPixel(int x, int y)`  
  _public_
- **method** `int[] getPixels()`  
  _public_
- **ctor** `getWidth()`
- **method** `int getWidth()`  
  _public_
- **ctor** `if(x < 0)`
- **method** `else if(x >= this.width)`
- **ctor** `if(y < 0)`
- **method** `else if(y >= this.height)`
- **method** `public PixelProvider(@Nonnull BufferedImage image)`
- **method** `public PixelProvider(PixelProvider other)`
- **method** `new PixelProvider(this)`
- **method** `void setPixel(int x, int y, int pixel)`  
  _public_
- **method** `String toString()`  
  _public_

