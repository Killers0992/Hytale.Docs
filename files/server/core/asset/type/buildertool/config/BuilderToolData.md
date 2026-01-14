# server/core/asset/type/buildertool/config/BuilderToolData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/buildertool/config/BuilderToolData.java`

## Types

### class `BuilderToolData`

```java
public class BuilderToolData implements NetworkSerializable<ItemBuilderToolData> /* */
```

#### Fields

- `BuilderCodec<BuilderToolData> CODEC`  
  _final_
- `BuilderToolData DEFAULT`  
  _final_
- `int i`
- `ItemBuilderToolData packet`
- `return packet`
- `BuilderTool[] tools`  
  _protected_
- `String[] ui`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new BuilderToolData()`
- **method** `public BuilderToolData()`
- **method** `public BuilderToolData(String[] ui, BuilderTool[] tools)`
- **ctor** `for(int i = 0; i < this.tools.length; i++)`
- **method** `BuilderTool[] getTools()`  
  _public_
- **method** `String[] getUi()`  
  _public_
- **method** `new ItemBuilderToolData()`
- **method** `ItemBuilderToolData toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

