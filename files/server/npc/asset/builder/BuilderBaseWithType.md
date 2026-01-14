# server/npc/asset/builder/BuilderBaseWithType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderBaseWithType.java`

## Types

### class `BuilderBaseWithType`

```java
abstract class BuilderBaseWithType extends BuilderBase<T> /* */ implements ISpawnable /* */ implements ISpawnable /* */
```

#### Fields

- `String type`  
  _private_

#### Methods / Constructors

- **method** `String getType()`  
  _public_
- **method** `Builder<T> readCommonConfig(JsonElement data)`  
  _public_
- **ctor** `readCommonConfig(data)`
- **method** `void readTypeKey(@Nonnull JsonElement data, String typeKey)`  
  _protected_
- **method** `void readTypeKey(@Nonnull JsonElement data)`  
  _protected_
- **ctor** `readTypeKey(data, "Type")`

