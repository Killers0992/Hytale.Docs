# common/thread/HytaleForkJoinThreadFactory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/thread/HytaleForkJoinThreadFactory.java`

## Types

### class `HytaleForkJoinThreadFactory`

```java
public class HytaleForkJoinThreadFactory implements ForkJoinPool.ForkJoinWorkerThreadFactory /* */
```

#### Fields

- `StackTraceElement[] initStack`  
  _final_

#### Methods / Constructors

- **method** `StackTraceElement[] getInitStack()`  
  _public_
- **ctor** `getStackTrace()`
- **method** `ForkJoinWorkerThread newThread(@Nonnull ForkJoinPool pool)`  
  _public_
- **ctor** `super(pool)`
- **method** `new WorkerThread(pool)`
- **method** `protected WorkerThread(@Nonnull ForkJoinPool pool)`

### class `WorkerThread`

```java
static class WorkerThread extends ForkJoinWorkerThread implements InitStackThread
```

#### Fields

- `StackTraceElement[] initStack`  
  _final_

#### Methods / Constructors

- **method** `StackTraceElement[] getInitStack()`  
  _public_
- **ctor** `getStackTrace()`
- **ctor** `super(pool)`
- **method** `protected WorkerThread(@Nonnull ForkJoinPool pool)`

