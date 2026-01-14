# server/worldgen/HytaleWorldGenProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/HytaleWorldGenProvider.java`

## Types

### class `HytaleWorldGenProvider`

```java
public class HytaleWorldGenProvider implements IWorldGenProvider /* */
```

#### Fields

- `BuilderCodec<HytaleWorldGenProvider> CODEC`  
  _final_
- `String ID`  
  _final_
- `String name`  
  _private_
- `String path`  
  _private_
- `Path worldGenPath`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(Error e)`
- **ctor** `get(this.path)`
- **method** `IWorldGen getGenerator()`  
  _public_
- **ctor** `getWorldGenPath()`
- **ctor** `if(this.path != null)`
- **ctor** `load()`
- **ctor** `resolve(this.name)`
- **method** `String toString()`  
  _public_
- **method** `new WorldGenLoadException("Failed to load world gen!", e)`

