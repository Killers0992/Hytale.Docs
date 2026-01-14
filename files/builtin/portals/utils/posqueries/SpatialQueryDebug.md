# builtin/portals/utils/posqueries/SpatialQueryDebug.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/SpatialQueryDebug.java`

## Types

### class `SpatialQueryDebug`

```java
public class SpatialQueryDebug
```

#### Fields

- `StringBuilder builder`  
  _final_
- `String indent`  
  _private_
- `Stack<String> scope`  
  _private_
- `String scopeReason`
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **ctor** `add(scopeReason)`
- **ctor** `appendLine("SPATIAL QUERY DEBUG")`
- **method** `SpatialQueryDebug appendLine(String string)`  
  _public_
- **method** `String fmt(Vector3d point)`  
  _public_
- **method** `SpatialQueryDebug indent(String scopeReason)`  
  _public_
- **ctor** `log(this.indent + "| " + this.indent)`
- **ctor** `log(this.indent + "⮑ " + this.indent)`
- **ctor** `pop()`
- **method** `public SpatialQueryDebug()`
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `SpatialQueryDebug unindent()`  
  _public_

