# server/core/asset/type/item/config/ItemTool$DurabilityLossBlockTypes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemTool$DurabilityLossBlockTypes.java`

## Types

### class `DurabilityLossBlockTypes`

```java
public class DurabilityLossBlockTypes
```

#### Fields

- `String blockSet`
- `int[] blockSetIndexes`  
  _protected_
- `String[] blockSets`  
  _protected_
- `int[] blockTypeIndexes`  
  _protected_
- `int[] blockTypeIndexes`
- `String[] blockTypes`  
  _protected_
- `BuilderCodec<DurabilityLossBlockTypes> CODEC`  
  _final_
- `double durabilityLossOnHit`  
  _protected_
- `int i`
- `int i`
- `int index`
- `int index`
- `String key`

#### Methods / Constructors

- **ctor** `afterDecode(item -> { if (item.blockSets != null)`
- **ctor** `build()`
- **method** `protected DurabilityLossBlockTypes()`
- **method** `public DurabilityLossBlockTypes(String[] blockTypes, String[] blockSets, double durabilityLossOnHit)`
- **ctor** `for(int i = 0; i < item.blockSets.length; i++)`
- **ctor** `for(int i = 0; i < this.blockTypes.length; i++)`
- **method** `int[] getBlockSetIndexes()`  
  _public_
- **method** `String[] getBlockSets()`  
  _public_
- **method** `int[] getBlockTypeIndexes()`  
  _public_
- **method** `String[] getBlockTypes()`  
  _public_
- **method** `double getDurabilityLossOnHit()`  
  _public_
- **ctor** `getIndex(blockSet)`
- **ctor** `getIndex(key)`
- **ctor** `if(this.blockTypes != null && this.blockTypeIndexes == null)`
- **method** `new IllegalArgumentException("Unknown key! " + blockSet)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `String toString()`  
  _public_

