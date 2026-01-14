# server/core/asset/LoadAssetEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/LoadAssetEvent.java`

## Types

### class `LoadAssetEvent`

```java
public class LoadAssetEvent implements IEvent<Void> /* */
```

#### Fields

- `long bootStart`  
  _final_
- `short PRIORITY_LOAD_COMMON`  
  _final_
- `short PRIORITY_LOAD_LATE`  
  _final_
- `short PRIORITY_LOAD_REGISTRY`  
  _final_
- `List<String> reasons`  
  _final_
- `boolean shouldShutdown`  
  _private_

#### Methods / Constructors

- **ctor** `add(reason)`
- **method** `void failed(boolean shouldShutdown, String reason)`  
  _public_
- **method** `long getBootStart()`  
  _public_
- **method** `List<String> getReasons()`  
  _public_
- **method** `boolean isShouldShutdown()`  
  _public_
- **method** `public LoadAssetEvent(long bootStart)`
- **method** `new ObjectArrayList()`
- **method** `String toString()`  
  _public_

