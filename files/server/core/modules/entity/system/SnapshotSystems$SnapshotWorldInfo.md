# server/core/modules/entity/system/SnapshotSystems$SnapshotWorldInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/SnapshotSystems$SnapshotWorldInfo.java`

## Types

### class `SnapshotWorldInfo`

```java
public class SnapshotWorldInfo implements Resource<EntityStore> /* */
```

#### Fields

- `int currentTick`  
  _private_
- `long historyLength`  
  _private_
- `int historySize`  
  _private_
- `int tickLengthNanos`  
  _private_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `SnapshotWorldInfo> getResourceType()`
- **ctor** `getSnapshotWorldInfoResourceType()`
- **method** `public SnapshotWorldInfo(int tickLengthNanos, long historyLength, int historySize, int currentTick)`
- **method** `new SnapshotWorldInfo(this.tickLengthNanos, this.historyLength, this.historySize, this.currentTick)`
- **method** `public SnapshotWorldInfo()`

