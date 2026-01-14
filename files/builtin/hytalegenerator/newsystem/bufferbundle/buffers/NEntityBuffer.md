# builtin/hytalegenerator/newsystem/bufferbundle/buffers/NEntityBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/bufferbundle/buffers/NEntityBuffer.java`

## Types

### class `NEntityBuffer`

```java
public class NEntityBuffer extends NBuffer /* */
```

#### Fields

- `List<EntityPlacementData> entities`  
  _private_
- `boolean isReference`  
  _private_
- `long size_bytes`

#### Methods / Constructors

- **ctor** `accept(entity)`
- **ctor** `add(entityPlacementData)`
- **method** `void addEntity(@Nonnull EntityPlacementData entityPlacementData)`  
  _public_
- **method** `void copyFrom(@Nonnull NEntityBuffer sourceBuffer)`  
  _public_
- **ctor** `for(EntityPlacementData entity : this.entities)`
- **ctor** `for(EntityPlacementData entity : this.entities)`
- **method** `void forEach(@Nonnull Consumer<EntityPlacementData> consumer)`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **ctor** `if(this.entities == null)`
- **ctor** `if(this.entities == null)`
- **ctor** `if(this.entities != null)`
- **ctor** `Report(size_bytes)`
- **ctor** `size()`
- **ctor** `size_bytes()`

