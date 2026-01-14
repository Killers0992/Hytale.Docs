# server/core/asset/type/item/config/ItemTool.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemTool.java`

## Types

### class `ItemTool`

```java
public class ItemTool implements NetworkSerializable<ItemTool> /* */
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
- `BuilderCodec<ItemTool> CODEC`  
  _final_
- `BuilderCodec<DurabilityLossBlockTypes> CODEC`  
  _final_
- `DurabilityLossBlockTypes[] durabilityLossBlockTypes`  
  _protected_
- `double durabilityLossOnHit`  
  _protected_
- `String hitSoundLayerId`  
  _protected_
- `int hitSoundLayerIndex`  
  _transient_
- `int i`
- `int i`
- `String incorrectMaterialSoundLayerId`  
  _protected_
- `int incorrectMaterialSoundLayerIndex`  
  _transient_
- `int index`
- `int index`
- `String key`
- `ItemTool packet`
- `return packet`
- `ItemToolSpec[] specs`  
  _protected_
- `float speed`  
  _protected_

#### Methods / Constructors

- **ctor** `afterDecode(item -> { if (item.blockSets != null)`
- **ctor** `build()`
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
- **method** `DurabilityLossBlockTypes[] getDurabilityLossBlockTypes()`  
  _public_
- **method** `double getDurabilityLossOnHit()`  
  _public_
- **method** `int getHitSoundLayerIndex()`  
  _public_
- **method** `int getIncorrectMaterialSoundLayerIndex()`  
  _public_
- **ctor** `getIndex(this.hitSoundLayerId)`
- **ctor** `getIndex(this.incorrectMaterialSoundLayerId)`
- **ctor** `getIndex(blockSet)`
- **ctor** `getIndex(key)`
- **method** `ItemToolSpec[] getSpecs()`  
  _public_
- **method** `float getSpeed()`  
  _public_
- **ctor** `if(this.hitSoundLayerId != null)`
- **ctor** `if(this.incorrectMaterialSoundLayerId != null)`
- **ctor** `if(this.specs != null && this.specs.length > 0)`
- **ctor** `if(this.blockTypes != null && this.blockTypeIndexes == null)`
- **method** `new IllegalArgumentException("Unknown key! " + blockSet)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `public ItemTool(ItemToolSpec[] specs, float speed, DurabilityLossBlockTypes[] durabilityLossBlockTypes)`
- **method** `new ItemTool()`
- **method** `protected ItemTool()`
- **method** `void processConfig()`  
  _protected_
- **method** `ItemTool toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `DurabilityLossBlockTypes`

```java
static class DurabilityLossBlockTypes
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

