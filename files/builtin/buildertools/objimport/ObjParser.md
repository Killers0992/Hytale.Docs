# builtin/buildertools/objimport/ObjParser.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/objimport/ObjParser.java`

## Types

### class `ObjParser`

```java
final class ObjParser
```

### class `ObjMesh`

```java
final class ObjMesh extends Record
```

#### Fields

- `float[] bounds`
- `List<String> faceMaterials`  
  _final_
- `List<int[]> faces`  
  _final_
- `List<int[]> faceUvIndices`  
  _final_
- `float maxX`
- `float minX`
- `String mtlLib`  
  _final_
- `List<float[]> uvCoordinates`  
  _final_
- `List<float[]> vertices`  
  _final_
- `float x`
- `float y`
- `float y`
- `float z`

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `List<String> faceMaterials()`  
  _public_
- **method** `List<int[]> faces()`  
  _public_
- **method** `List<int[]> faceUvIndices()`  
  _public_
- **ctor** `for(float[] v : this.vertices)`
- **ctor** `for(float[] v : this.vertices)`
- **ctor** `for(float[] v : this.vertices)`
- **method** `float[] getBounds()`  
  _public_
- **ctor** `getBounds()`
- **method** `float getHeight()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `boolean hasMaterials()`  
  _public_
- **method** `boolean hasUvCoordinates()`  
  _public_
- **ctor** `max(maxX, v[0])`
- **ctor** `max(maxY, v[1])`
- **ctor** `max(maxZ, v[2])`
- **ctor** `min(minX, v[0])`
- **ctor** `min(minY, v[1])`
- **ctor** `min(minZ, v[2])`
- **method** `String mtlLib()`  
  _public_
- **method** `public ObjMesh(List<float[]> vertices, List<float[]> uvCoordinates, List<int[]> faces, List<int[]> faceUvIndices, List<String> faceMaterials, @Nullable String mtlLib)`
- **method** `public ObjParseException(String message)`
- **ctor** `super(message)`
- **method** `String toString()`  
  _final_
- **method** `void transformXUpToYUp()`  
  _public_
- **method** `void transformZUpToYUp()`  
  _public_
- **method** `List<float[]> uvCoordinates()`  
  _public_
- **method** `List<float[]> vertices()`  
  _public_

### class `ObjParseException`

```java
static class ObjParseException extends Exception
```

#### Methods / Constructors

- **method** `public ObjParseException(String message)`
- **ctor** `super(message)`

