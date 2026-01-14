# server/npc/asset/builder/validators/NoDuplicatesValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/NoDuplicatesValidator.java`

## Types

### class `NoDuplicatesValidator`

```java
public class NoDuplicatesValidator extends Validator /* */
```

#### Fields

- `return false`
- `Iterable<T> iterable`  
  _final_
- `Set<T> set`
- `return true`
- `String variableName`  
  _final_

#### Methods / Constructors

- **method** `String errorMessage()`  
  _public_
- **ctor** `for(T each : this.iterable)`
- **method** `private NoDuplicatesValidator(Iterable<T> iterable, String variableName)`
- **method** `boolean test()`  
  _public_
- **method** `NoDuplicatesValidator<T> withAttributes(Iterable<T> iterable, String variableName)`

