# builtin/hytalegenerator/BlockMask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/BlockMask.java`

## Types

### class `BlockMask`

```java
public class BlockMask
```

#### Fields

- `MaterialSet defaultMask`  
  _private_
- `List<MaterialSet> destinationBlocks`  
  _final_
- `int i`
- `MaterialSet skippedBlocks`  
  _private_
- `List<MaterialSet> sourceBlocks`  
  _final_

#### Methods / Constructors

- **ctor** `add(source)`
- **ctor** `add(destination)`
- **method** `boolean canPlace(@Nonnull Material material)`  
  _public_
- **method** `boolean canPlace(int materialHash)`  
  _public_
- **method** `boolean canReplace(Material source, Material destination)`  
  _public_
- **method** `boolean canReplace(int sourceHash, int destinationHash)`  
  _public_
- **ctor** `for(int i = 0; i < this.sourceBlocks.size()`
- **method** `new MaterialSet()`
- **method** `new MaterialSet()`
- **method** `void putBlockMaskEntry(@Nonnull MaterialSet source, @Nonnull MaterialSet destination)`  
  _public_
- **method** `void setDefaultMask(@Nonnull MaterialSet materialSet)`  
  _public_
- **method** `void setSkippedBlocks(@Nonnull MaterialSet materialSet)`  
  _public_
- **ctor** `test(material)`
- **ctor** `test(materialHash)`
- **ctor** `test(destinationHash)`
- **ctor** `test(destinationHash)`

