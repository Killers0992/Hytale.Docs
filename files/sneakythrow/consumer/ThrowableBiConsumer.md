# sneakythrow/consumer/ThrowableBiConsumer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/sneakythrow/consumer/ThrowableBiConsumer.java`

## Types

### interface `ThrowableBiConsumer`

```java
public interface ThrowableBiConsumer extends Throwable> /* */ extends BiConsumer<T, U> /* */
```

#### Fields

- `throws E`

#### Methods / Constructors

- **method** `void accept(T t, U u)`  
  _default_
- **ctor** `acceptNow(t, u)`
- **method** `void acceptNow(T paramT, U paramU)`
- **ctor** `catch(Throwable e)`
- **ctor** `sneakyThrow(e)`

