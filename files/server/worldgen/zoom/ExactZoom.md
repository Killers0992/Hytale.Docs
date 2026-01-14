# server/worldgen/zoom/ExactZoom.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zoom/ExactZoom.java`

## Types

### class `ExactZoom`

```java
public class ExactZoom
```

#### Fields

- `Vector2i[] arr`
- `Vector2i back`
- `Zone.UniqueCandidate candidate`
- `Zone.UniqueCandidate[] candidates`
- `return candidates`
- `int count`
- `< count`
- `PixelDistanceProvider distanceProvider`  
  _final_
- `int dx`
- `int dx`
- `int dy`
- `int dy`
- `Zone.UniqueEntry entry`
- `return false`
- `return false`
- `int i`
- `int i`
- `BufferedImage image`
- `return image`
- `int index`
- `int ix`
- `int iy`
- `int j`
- `int len`
- `int n`
- `return null`
- `int offsetX`  
  _final_
- `int offsetY`  
  _final_
- `Vector2i pos`
- `Vector2i pos`
- `return pos`
- `ArrayList<Vector2i> positions`
- `Vector2i[] positions`
- `int px`
- `int py`
- `int radius`
- `int radius`
- `int radius2`
- `int radius2`
- `int searchRadius`
- `int searchRadius`
- `int size`
- `PixelProvider source`  
  _final_
- `PixelProvider source`
- `return true`
- `int x`
- `int y`
- `double zoomX`  
  _final_
- `double zoomY`  
  _final_

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `copy()`
- **method** `double distanceToNextPixel(double x, double y)`  
  _public_
- **method** `public ExactZoom(@Nonnull PixelProvider source, double zoomX, double zoomY, int offsetX, int offsetY)`
- **method** `new ExactZoom(source, this.zoomX, this.zoomY, this.offsetX, this.offsetY)`
- **method** `BufferedImage exportImage()`  
  _public_
- **ctor** `for(int i = 0; i < candidates.length; i++)`
- **ctor** `for(int dy = -radius; dy <= radius; dy++)`
- **ctor** `for(int dx = -radius; dx <= radius; dx++)`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `for(int j = 0; j < count; j++)`
- **ctor** `for(int dy = -radius; dy <= radius; dy++)`
- **ctor** `for(int dx = -radius; dx <= radius; dx++)`
- **ctor** `for(int x = 0; x < this.source.getWidth()`
- **ctor** `for(int y = 0; y < this.source.getHeight()`
- **method** `int generate(double x, double y)`  
  _public_
- **method** `Zone.UniqueCandidate[] generateUniqueZoneCandidates(Zone.UniqueEntry[] entries, int maxPositions)`  
  _public_
- **method** `ExactZoom generateUniqueZones(Zone.UniqueCandidate[] candidates, FastRandom random, List<Zone.Unique> zones)`  
  _public_
- **ctor** `get(j * n)`
- **method** `PixelDistanceProvider getDistanceProvider()`  
  _public_
- **ctor** `getPixel(px, py)`
- **ctor** `if(x < 0.0D || y < 0.0D)`
- **ctor** `if(pos == null)`
- **ctor** `if(dx * dx + dy * dy <= radius2)`
- **ctor** `if(size > maxPositions)`
- **method** `boolean inBounds(double x, double y)`  
  _public_
- **ctor** `max(1, size / maxPositions)`
- **ctor** `nextInt(len)`
- **ctor** `padding()`
- **ctor** `padding()`
- **method** `new PixelDistanceProvider(source)`
- **ctor** `positions()`
- **ctor** `radius()`
- **ctor** `radius()`
- **ctor** `selectCandidatePosition(candidate, source, random)`
- **method** `Vector2i selectCandidatePosition(Zone.UniqueCandidate candidate, PixelProvider source, FastRandom random)`  
  _static_
- **ctor** `size()`
- **method** `boolean testZoneFit(Zone.UniqueEntry entry, PixelProvider source, int x, int y, int radius)`  
  _static_
- **method** `String toString()`  
  _public_
- **ctor** `UniqueCandidate(entry, arr)`
- **ctor** `while(len > 0)`

