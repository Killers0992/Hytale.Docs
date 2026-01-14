# server/core/asset/type/buildertool/config/args/ToolArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/buildertool/config/args/ToolArg.java`

## Types

### class `ToolArg`

```java
abstract class ToolArg implements NetworkSerializable<BuilderToolArg>
```

#### Fields

- `CodecMapCodec<ToolArg> CODEC`  
  _final_
- `BuilderCodec<ToolArg> DEFAULT_CODEC`  
  _final_
- `BuilderToolArg packet`
- `return packet`
- `boolean required`  
  _protected_
- `throws ToolArgException`
- `T value`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new BuilderToolArg()`
- **method** `new CodecMapCodec("Type")`
- **method** `T fromString(@Nonnull String paramString)`  
  _abstract_
- **method** `Codec<T> getCodec()`  
  _abstract_
- **method** `T getValue()`  
  _public_
- **method** `boolean isRequired()`  
  _public_
- **ctor** `setupPacket(packet)`
- **method** `void setupPacket(BuilderToolArg paramBuilderToolArg)`  
  _abstract_
- **method** `BuilderToolArg toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

