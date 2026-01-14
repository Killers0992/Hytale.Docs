# server/core/asset/type/blockhitbox/BlockBoundingBoxes$RotatedVariantBoxes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blockhitbox/BlockBoundingBoxes$RotatedVariantBoxes.java`

## Types

### class `RotatedVariantBoxes`

```java
public class RotatedVariantBoxes
```

#### Fields

- `Box boundingBox`  
  _protected_
- `Box box`
- `Box[] detailBoxes`  
  _protected_
- `return false`
- `int i`
- `return true`

#### Methods / Constructors

- **method** `new Box()`
- **method** `boolean containsPosition(double x, double y, double z)`  
  _public_
- **ctor** `containsPosition(x, y, z)`
- **ctor** `for(int i = 0; i < boxes.length;)`
- **ctor** `for(Box detailBox : this.detailBoxes)`
- **method** `Box getBoundingBox()`  
  _public_
- **method** `Box[] getDetailBoxes()`  
  _public_
- **method** `boolean hasDetailBoxes()`  
  _public_
- **ctor** `if(boxes == null || boxes.length == 0)`
- **ctor** `if(boxes.length == 1)`
- **ctor** `return(this.detailBoxes.length > 1)`
- **method** `public RotatedVariantBoxes(@Nullable Box[] boxes)`
- **ctor** `union(boxes[i])`

