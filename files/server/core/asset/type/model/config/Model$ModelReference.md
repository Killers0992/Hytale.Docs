# server/core/asset/type/model/config/Model$ModelReference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/Model$ModelReference.java`

## Types

### class `ModelReference`

```java
public class ModelReference
```

#### Fields

- `BuilderCodec<ModelReference> CODEC`  
  _final_
- `ModelReference DEFAULT_PLAYER_MODEL`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `ModelAsset modelAsset`
- `String modelAssetId`  
  _private_
- `return null`
- `String> randomAttachmentIds`
- `int result`
- `return result`
- `float scale`  
  _private_
- `boolean staticModel`  
  _private_
- `ModelReference that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `createScaledModel(modelAsset, this.scale, this.randomAttachmentIds, null, this.staticModel)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.randomAttachmentIds, that.randomAttachmentIds)`
- **ctor** `getAsset(this.modelAssetId)`
- **method** `String getModelAssetId()`  
  _public_
- **method** `String> getRandomAttachmentIds()`
- **method** `float getScale()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `boolean isStaticModel()`  
  _public_
- **method** `new ModelReference("Player", -1.0F, null, false)`
- **method** `public ModelReference(String modelAssetId, float scale, Map<String, String> randomAttachmentIds)`
- **method** `public ModelReference(String modelAssetId, float scale, Map<String, String> randomAttachmentIds, boolean staticModel)`
- **method** `protected ModelReference()`
- **ctor** `this(modelAssetId, scale, randomAttachmentIds, false)`
- **method** `Model toModel()`  
  _public_
- **method** `String toString()`  
  _public_

