# server/worldgen/util/cache/CleanupRunnable.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/cache/CleanupRunnable.java`

## Types

### class `CleanupRunnable`

```java
public class CleanupRunnable implements Runnable /* */
```

#### Fields

- `V> cache`
- `HytaleLogger LOGGER`  
  _final_
- `V>> reference`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `cleanup()`
- **method** `public CleanupRunnable(WeakReference<Cache<K, V>> reference)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `log("Failed to run cache cleanup!")`
- **method** `void run()`  
  _public_

