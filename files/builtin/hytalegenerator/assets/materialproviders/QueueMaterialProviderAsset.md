# builtin/hytalegenerator/assets/materialproviders/QueueMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/QueueMaterialProviderAsset.java`

## Types

### class `QueueMaterialProviderAsset`

```java
public class QueueMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `BuilderCodec<QueueMaterialProviderAsset> CODEC`  
  _final_
- `MaterialProviderAsset[] queue`  
  _private_
- `ArrayList<MaterialProvider<Material>> queueList`

#### Methods / Constructors

- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `for(MaterialProviderAsset m : this.queue)`
- **ctor** `if(m == null)`
- **ctor** `noMaterialProvider()`
- **method** `new QueueMaterialProvider(queueList)`
- **ctor** `warning("Null element in queue provided.")`

