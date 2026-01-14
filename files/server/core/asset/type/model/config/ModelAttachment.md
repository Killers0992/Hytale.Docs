# server/core/asset/type/model/config/ModelAttachment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/ModelAttachment.java`

## Types

### class `ModelAttachment`

```java
public class ModelAttachment implements NetworkSerializable<ModelAttachment> /* */
```

#### Fields

- `BuilderCodec<ModelAttachment> CODEC`  
  _final_
- `String gradientId`  
  _protected_
- `String gradientSet`  
  _protected_
- `String model`  
  _protected_
- `ModelAttachment packet`
- `return packet`
- `String texture`  
  _protected_
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getGradientId()`  
  _public_
- **method** `String getGradientSet()`  
  _public_
- **method** `String getModel()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **method** `public ModelAttachment(String model, String texture, String gradientSet, String gradientId, double weight)`
- **method** `new ModelAttachment()`
- **method** `protected ModelAttachment()`
- **method** `ModelAttachment toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

