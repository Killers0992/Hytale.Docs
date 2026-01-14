# server/core/asset/type/blocktype/config/CustomModelTexture.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/CustomModelTexture.java`

## Types

### class `CustomModelTexture`

```java
public class CustomModelTexture
```

#### Fields

- `BuilderCodec<CustomModelTexture> CODEC`  
  _static_
- `String texture`  
  _private_
- `int weight`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CustomModelTexture()`
- **method** `public CustomModelTexture(String texture, int weight)`
- **method** `String getTexture()`  
  _public_
- **method** `int getWeight()`  
  _public_
- **method** `new ModelTexture(this.texture, this.weight / totalWight)`
- **method** `ModelTexture toPacket(float totalWight)`  
  _public_
- **method** `String toString()`  
  _public_

