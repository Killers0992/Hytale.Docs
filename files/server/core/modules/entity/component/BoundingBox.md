# server/core/modules/entity/component/BoundingBox.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/component/BoundingBox.java`

## Types

### class `BoundingBox`

```java
public class BoundingBox implements Component<EntityStore>
```

#### Fields

- `Box boundingBox`  
  _final_
- `DetailBox[]> detailBoxes`

#### Methods / Constructors

- **ctor** `assign(boundingBox)`
- **method** `public BoundingBox(@Nonnull Box boundingBox)`
- **method** `new BoundingBox(this.boundingBox)`
- **method** `public BoundingBox()`
- **method** `new Box()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Box getBoundingBox()`  
  _public_
- **ctor** `getBoundingBoxComponentType()`
- **method** `BoundingBox> getComponentType()`
- **method** `DetailBox[]> getDetailBoxes()`
- **ctor** `setBoundingBox(boundingBox)`
- **method** `void setBoundingBox(@Nonnull Box boundingBox)`  
  _public_
- **method** `void setDetailBoxes(Map<String, DetailBox[]> detailBoxes)`  
  _public_

