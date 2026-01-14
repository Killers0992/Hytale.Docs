# server/core/command/system/arguments/types/RelativeInteger.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/RelativeInteger.java`

## Types

### class `RelativeInteger`

```java
public class RelativeInteger
```

#### Fields

- `BuilderCodec<RelativeInteger> CODEC`  
  _final_
- `boolean isRelative`  
  _private_
- `return null`
- `boolean relative`
- `int value`  
  _private_
- `int value`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **ctor** `contains("~")`
- **method** `int getRawValue()`  
  _public_
- **method** `boolean isRelative()`  
  _public_
- **method** `RelativeInteger parse(@Nonnull String input, @Nonnull ParseResult parseResult)`  
  _static_
- **ctor** `parseInt(input)`
- **method** `public RelativeInteger(int value, boolean isRelative)`
- **method** `protected RelativeInteger()`
- **method** `new RelativeInteger(value, relative)`
- **method** `int resolve(int baseValue)`  
  _public_
- **method** `String toString()`  
  _public_

