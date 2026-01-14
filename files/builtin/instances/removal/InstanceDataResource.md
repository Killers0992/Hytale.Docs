# builtin/instances/removal/InstanceDataResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/removal/InstanceDataResource.java`

## Types

### class `InstanceDataResource`

```java
public class InstanceDataResource implements Resource<ChunkStore>
```

#### Fields

- `BuilderCodec<InstanceDataResource> CODEC`  
  _final_
- `boolean hadPlayer`  
  _private_
- `Instant idleTimeoutTimer`  
  _private_
- `boolean isRemoving`  
  _private_
- `Instant timeoutTimer`  
  _private_
- `Instant worldTimeoutTimer`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `InstanceDataResource clone()`  
  _public_
- **method** `Instant getIdleTimeoutTimer()`  
  _public_
- **ctor** `getInstanceDataResourceType()`
- **method** `InstanceDataResource> getResourceType()`
- **method** `Instant getTimeoutTimer()`  
  _public_
- **method** `Instant getWorldTimeoutTimer()`  
  _public_
- **method** `boolean hadPlayer()`  
  _public_
- **method** `new InstanceDataResource()`
- **method** `boolean isRemoving()`  
  _public_
- **method** `void setHadPlayer(boolean hadPlayer)`  
  _public_
- **method** `void setIdleTimeoutTimer(Instant idleTimeoutTimer)`  
  _public_
- **method** `void setRemoving(boolean removing)`  
  _public_
- **method** `void setTimeoutTimer(Instant timeoutTimer)`  
  _public_
- **method** `void setWorldTimeoutTimer(Instant worldTimeoutTimer)`  
  _public_

