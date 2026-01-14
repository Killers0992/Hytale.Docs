# builtin/buildertools/BuilderToolsPlugin$CachedAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/BuilderToolsPlugin$CachedAccessor.java`

## Types

### class `CachedAccessor`

```java
public class CachedAccessor extends AbstractCachedAccessor /* */
```

#### Fields

- `int BLOCKS_COMPONENT`  
  _final_
- `CachedAccessor cachedAccessor`
- `return cachedAccessor`
- `int FLUID_COMPONENT`  
  _final_
- `int PHYSICS_COMPONENT`  
  _final_
- `ThreadLocal<CachedAccessor> THREAD_LOCAL`  
  _final_

#### Methods / Constructors

- **method** `public CachedAccessor()`
- **ctor** `get()`
- **method** `BlockPhysics getBlockPhysics(int cx, int cy, int cz)`  
  _public_
- **method** `BlockSection getBlockSection(int cx, int cy, int cz)`  
  _public_
- **method** `FluidSection getFluidSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `init(accessor, cx, cy, cz, radius)`
- **method** `CachedAccessor of(ComponentAccessor<ChunkStore> accessor, int cx, int cy, int cz, int radius)`  
  _static_
- **ctor** `super(3)`
- **ctor** `withInitial(CachedAccessor::new)`

