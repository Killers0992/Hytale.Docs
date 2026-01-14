# server/core/HytaleServerConfig$ConnectionTimeouts.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/HytaleServerConfig$ConnectionTimeouts.java`

## Types

### class `ConnectionTimeouts`

```java
public class ConnectionTimeouts
```

#### Fields

- `Duration authTimeout`  
  _private_
- `Codec<ConnectionTimeouts> CODEC`  
  _final_
- `Duration DEFAULT_AUTH_TIMEOUT`  
  _final_
- `Duration DEFAULT_INITIAL_TIMEOUT`  
  _final_
- `Duration DEFAULT_PLAY_TIMEOUT`  
  _final_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Duration initialTimeout`  
  _private_
- `Duration> joinTimeouts`
- `Duration playTimeout`  
  _private_
- `Duration> unmodifiableJoinTimeouts`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public ConnectionTimeouts(HytaleServerConfig hytaleServerConfig)`
- **method** `public ConnectionTimeouts()`
- **method** `Duration getAuthTimeout()`  
  _public_
- **method** `Duration getInitialTimeout()`  
  _public_
- **method** `Duration> getJoinTimeouts()`
- **method** `Duration getPlayTimeout()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `of(10L, ChronoUnit.SECONDS)`
- **ctor** `of(30L, ChronoUnit.SECONDS)`
- **ctor** `of(1L, ChronoUnit.MINUTES)`
- **method** `void setAuthTimeout(Duration authTimeout)`  
  _public_
- **method** `void setInitialTimeout(Duration initialTimeout)`  
  _public_
- **method** `void setJoinTimeouts(Map<String, Duration> joinTimeouts)`  
  _public_
- **method** `void setPlayTimeout(Duration playTimeout)`  
  _public_
- **ctor** `unmodifiableMap(this.joinTimeouts)`

