# component/Store$ProcessingCounter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/Store$ProcessingCounter.java`

## Types

### class `ProcessingCounter`

```java
class ProcessingCounter implements Lock /* */
```

#### Fields

- `int count`  
  _private_

#### Methods / Constructors

- **method** `boolean isHeld()`  
  _public_
- **method** `void lock()`  
  _public_
- **method** `void lockInterruptibly()`  
  _public_
- **method** `Condition newCondition()`  
  _public_
- **ctor** `return(this.count > 0)`
- **method** `boolean tryLock()`  
  _public_
- **method** `boolean tryLock(long time, @Nonnull TimeUnit unit)`  
  _public_
- **method** `void unlock()`  
  _public_
- **method** `new UnsupportedOperationException("Conditions are not supported")`

