# builtin/adventure/objectives/historydata/CommonObjectiveHistoryData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/historydata/CommonObjectiveHistoryData.java`

## Types

### class `CommonObjectiveHistoryData`

```java
abstract class CommonObjectiveHistoryData
```

#### Fields

- `BuilderCodec<CommonObjectiveHistoryData> BASE_CODEC`  
  _final_
- `String category`  
  _protected_
- `CodecMapCodec<CommonObjectiveHistoryData> CODEC`  
  _final_
- `String id`  
  _protected_
- `Instant lastCompletionTimestamp`  
  _protected_
- `int timesCompleted`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **method** `public CommonObjectiveHistoryData(String id, String category)`
- **method** `protected CommonObjectiveHistoryData()`
- **method** `void completed()`  
  _protected_
- **method** `String getCategory()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `Instant getLastCompletionTimestamp()`  
  _public_
- **method** `int getTimesCompleted()`  
  _public_
- **ctor** `now()`
- **ctor** `now()`
- **method** `String toString()`  
  _public_

