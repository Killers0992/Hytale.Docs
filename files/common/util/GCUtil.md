# common/util/GCUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/GCUtil.java`

## Types

### class `GCUtil`

```java
public class GCUtil
```

#### Fields

- `NotificationEmitter emitter`
- `List<GarbageCollectorMXBean> gcBeans`
- `GarbageCollectionNotificationInfo info`

#### Methods / Constructors

- **ctor** `accept(info)`
- **ctor** `for(GarbageCollectorMXBean gcBean : gcBeans)`
- **ctor** `getGarbageCollectorMXBeans()`
- **method** `void register(@Nonnull Consumer<GarbageCollectionNotificationInfo> consumer)`  
  _static_

