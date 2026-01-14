# function/supplier/CachedSupplier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/function/supplier/CachedSupplier.java`

## Types

### class `CachedSupplier`

```java
public class CachedSupplier implements Supplier<T>
```

#### Fields

- `Supplier<T> delegate`  
  _final_
- `boolean initialized`  
  _transient_
- `T t`
- `return t`
- `T value`  
  _transient_

#### Methods / Constructors

- **method** `public CachedSupplier(Supplier<T> delegate)`
- **method** `T get()`  
  _public_
- **ctor** `get()`
- **method** `T getValue()`  
  _public_
- **ctor** `if(!this.initialized)`
- **ctor** `if(!this.initialized)`
- **ctor** `if(this.initialized)`
- **method** `void invalidate()`  
  _public_
- **ctor** `synchronized(this)`
- **ctor** `synchronized(this)`

