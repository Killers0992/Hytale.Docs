# server/worldgen/zone/Zone$UniqueEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zone/Zone$UniqueEntry.java`

## Types

### class `UniqueEntry`

```java
final class UniqueEntry extends Record /* */
```

#### Fields

- `int color`  
  _final_
- `UniqueEntry[] EMPTY_ARRAY`  
  _final_
- `return false`
- `int padding`  
  _final_
- `int[] parent`  
  _final_
- `int radius`  
  _final_
- `return true`
- `Zone zone`  
  _final_

#### Methods / Constructors

- **method** `int color()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(int p : this.parent)`
- **method** `int hashCode()`  
  _final_
- **ctor** `if(p == color)`
- **method** `boolean matchesParent(int color)`  
  _public_
- **method** `int padding()`  
  _public_
- **method** `int[] parent()`  
  _public_
- **method** `int radius()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `public UniqueEntry(@Nonnull Zone zone, int color, int[] parent, int radius, int padding)`
- **method** `Zone zone()`  
  _public_

