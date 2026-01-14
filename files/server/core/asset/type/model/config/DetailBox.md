# server/core/asset/type/model/config/DetailBox.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/DetailBox.java`

## Types

### class `DetailBox`

```java
public class DetailBox implements NetworkSerializable<DetailBox> /* */
```

#### Fields

- `Box box`  
  _protected_
- `BuilderCodec<DetailBox> CODEC`  
  _final_
- `Vector3d offset`  
  _protected_

#### Methods / Constructors

- **ctor** `assign(other.offset)`
- **ctor** `assign(other.box)`
- **ctor** `build()`
- **method** `public DetailBox(Vector3d offset, Box box)`
- **method** `public DetailBox(DetailBox other)`
- **method** `public DetailBox()`
- **method** `Box getBox()`  
  _public_
- **method** `Vector3d getOffset()`  
  _public_
- **method** `DetailBox scaled(float scale)`  
  _public_
- **method** `DetailBox toPacket()`  
  _public_

