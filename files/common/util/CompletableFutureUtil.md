# common/util/CompletableFutureUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/CompletableFutureUtil.java`

## Types

### class `CompletableFutureUtil`

```java
public class CompletableFutureUtil
```

#### Fields

- `CompletableFuture<?> all`
- `int done`
- `?> fn`
- `long last`
- `int listSize`
- `long nanosProgress`
- `long now`
- `CompletableFuture<T> out`
- `return out`

#### Methods / Constructors

- **method** `CompletableFuture<T> _catch(@Nonnull CompletableFuture<T> future)`
- **ctor** `accept(done / listSize, done, listSize)`
- **ctor** `accept(1.0D, listSize, listSize)`
- **method** `void accept(double param1Double, int param1Int1, int param1Int2)`
- **ctor** `cancel(false)`
- **ctor** `complete(result)`
- **ctor** `completeExceptionally(throwable)`
- **method** `CompletableFuture<T> completionCanceled()`
- **ctor** `for(CompletableFuture<?> c : list)`
- **ctor** `if(throwable != null)`
- **method** `boolean isCanceled(Throwable throwable)`  
  _static_
- **ctor** `join()`
- **method** `void joinWithProgress(@Nonnull List<CompletableFuture<?>> list, @Nonnull ProgressConsumer callback, int millisSleep, int millisProgress)`  
  _static_
- **ctor** `nanoTime()`
- **ctor** `size()`
- **ctor** `sleep(millisSleep)`
- **ctor** `super(cause)`
- **method** `new TailedRuntimeException(throwable)`
- **method** `public TailedRuntimeException(Throwable cause)`
- **ctor** `toNanos(millisProgress)`
- **method** `CompletableFuture<T> whenComplete(@Nonnull CompletableFuture<T> future, @Nonnull CompletableFuture<T> callee)`

### interface `ProgressConsumer`

```java
static interface ProgressConsumer
```

#### Methods / Constructors

- **method** `void accept(double param1Double, int param1Int1, int param1Int2)`

### class `TailedRuntimeException`

```java
static class TailedRuntimeException extends RuntimeException /* */
```

#### Methods / Constructors

- **ctor** `super(cause)`
- **method** `public TailedRuntimeException(Throwable cause)`

