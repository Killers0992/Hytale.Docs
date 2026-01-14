# server/core/HytaleServerConfig$RateLimitConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/HytaleServerConfig$RateLimitConfig.java`

## Types

### class `RateLimitConfig`

```java
public class RateLimitConfig
```

#### Fields

- `Integer burstCapacity`  
  _private_
- `Codec<RateLimitConfig> CODEC`  
  _final_
- `int DEFAULT_BURST_CAPACITY`  
  _final_
- `int DEFAULT_PACKETS_PER_SECOND`  
  _final_
- `Boolean enabled`  
  _private_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Integer packetsPerSecond`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getBurstCapacity()`  
  _public_
- **method** `int getPacketsPerSecond()`  
  _public_
- **method** `boolean isEnabled()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `public RateLimitConfig()`
- **method** `public RateLimitConfig(HytaleServerConfig hytaleServerConfig)`
- **method** `void setBurstCapacity(int burstCapacity)`  
  _public_
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `void setPacketsPerSecond(int packetsPerSecond)`  
  _public_
- **ctor** `valueOf(enabled)`
- **ctor** `valueOf(packetsPerSecond)`
- **ctor** `valueOf(burstCapacity)`

