# server/core/asset/type/ambiencefx/config/AmbienceFXBlockSoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFXBlockSoundSet.java`

## Types

### class `AmbienceFXBlockSoundSet`

```java
public class AmbienceFXBlockSoundSet implements NetworkSerializable<AmbienceFXBlockSoundSet> /* */
```

#### Fields

- `String blockSoundSetId`  
  _protected_
- `int blockSoundSetIndex`  
  _transient_
- `BuilderCodec<AmbienceFXBlockSoundSet> CODEC`  
  _final_
- `Rangef DEFAULT_PERCENT`  
  _final_
- `AmbienceFXBlockSoundSet packet`
- `return packet`
- `Rangef percent`  
  _protected_

#### Methods / Constructors

- **method** `public AmbienceFXBlockSoundSet(String blockSoundSetId, Rangef percent)`
- **method** `new AmbienceFXBlockSoundSet()`
- **method** `protected AmbienceFXBlockSoundSet()`
- **ctor** `build()`
- **method** `String getBlockSoundSetId()`  
  _public_
- **ctor** `getIndex(this.blockSoundSetId)`
- **method** `Rangef getPercent()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `new Rangef(0.0F, 0.0F)`
- **method** `AmbienceFXBlockSoundSet toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

