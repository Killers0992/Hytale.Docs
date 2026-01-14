# server/core/modules/entityui/asset/CombatTextUIComponentAnimationEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entityui/asset/CombatTextUIComponentAnimationEvent.java`

## Types

### class `CombatTextUIComponentAnimationEvent`

```java
abstract class CombatTextUIComponentAnimationEvent implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, CombatTextUIComponentAnimationEvent>>
```

#### Fields

- `BuilderCodec<CombatTextUIComponentAnimationEvent> ABSTRACT_CODEC`  
  _final_
- `CombatTextUIComponentAnimationEvent> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `float endAt`  
  _private_
- `String id`  
  _protected_
- `CombatTextEntityUIComponentAnimationEvent packet`
- `return packet`
- `float startAt`  
  _private_
- `CombatTextEntityUIAnimationEventType type`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new CombatTextEntityUIComponentAnimationEvent()`
- **method** `CombatTextEntityUIComponentAnimationEvent generatePacket()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

