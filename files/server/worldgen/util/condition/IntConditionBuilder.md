# server/worldgen/util/condition/IntConditionBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/condition/IntConditionBuilder.java`

## Types

### class `IntConditionBuilder`

```java
public class IntConditionBuilder implements IntConsumer
```

#### Fields

- `return defaultCondition`
- `return false`
- `int first`  
  _private_
- `int nullValue`  
  _final_
- `IntSet set`  
  _private_
- `IntSet set`
- `Supplier<IntSet> setSupplier`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void accept(int value)`  
  _public_
- **ctor** `add(value)`
- **method** `boolean add(int value)`  
  _public_
- **ctor** `add(this.first)`
- **ctor** `add(value)`
- **method** `IIntCondition buildOrDefault(IIntCondition defaultCondition)`  
  _public_
- **ctor** `get()`
- **method** `new HashSetIntCondition(set)`
- **ctor** `if(value == this.first || value == this.nullValue)`
- **ctor** `if(this.first == this.nullValue)`
- **ctor** `if(this.set == null)`
- **method** `public IntConditionBuilder(Supplier<IntSet> setSupplier, int nullValue)`
- **ctor** `singleton(this.first)`

