# server/core/modules/physics/RestingSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/RestingSupport.java`

## Types

### class `RestingSupport`

```java
public class RestingSupport
```

#### Fields

- `WorldChunk chunk`
- `WorldChunk chunk`
- `return false`
- `return false`
- `int index`
- `int index`
- `int maxSize`
- `int[] supportBlocks`  
  _protected_
- `int supportMaxX`  
  _protected_
- `int supportMaxY`  
  _protected_
- `int supportMaxZ`  
  _protected_
- `int supportMinX`  
  _protected_
- `int supportMinY`  
  _protected_
- `int supportMinZ`  
  _protected_
- `return true`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `void clear()`  
  _public_
- **ctor** `floor(position.x + boundingBox.min.x)`
- **ctor** `floor(position.x + boundingBox.max.x)`
- **ctor** `floor(position.z + boundingBox.min.z)`
- **ctor** `floor(position.z + boundingBox.max.z)`
- **ctor** `floor(position.y + boundingBox.min.y)`
- **ctor** `floor(position.y + boundingBox.max.y)`
- **ctor** `for(int z = this.supportMinZ; z <= this.supportMaxZ; z++)`
- **ctor** `for(int x = this.supportMinX; x <= this.supportMaxX; x++)`
- **ctor** `for(int y = this.supportMinY; y <= this.supportMaxY; y++)`
- **ctor** `for(int z = this.supportMinZ; z <= this.supportMaxZ; z++)`
- **ctor** `for(int x = this.supportMinX; x <= this.supportMaxX; x++)`
- **ctor** `for(int y = this.supportMinY; y <= this.supportMaxY; y++)`
- **ctor** `for(int y = this.supportMinY; y <= this.supportMaxY; y++)`
- **ctor** `getBlock(x, y, z)`
- **method** `boolean hasChanged(@Nonnull World world)`  
  _public_
- **ctor** `if(this.supportBlocks == null)`
- **ctor** `if(chunk != null)`
- **ctor** `if(this.supportBlocks == null)`
- **ctor** `if(chunk != null)`
- **method** `void rest(@Nonnull World world, @Nonnull Box boundingBox, @Nonnull Vector3d position)`  
  _public_

