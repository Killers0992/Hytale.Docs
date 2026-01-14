# server/core/util/concurrent/ThreadUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/concurrent/ThreadUtil.java`

## Types

### class `ThreadUtil`

```java
public class ThreadUtil
```

#### Fields

- `Consumer<Thread> action`  
  _final_
- `AtomicLong count`
- `Thread creatingThread`
- `Predicate<Thread> predicate`  
  _final_
- `Thread t`
- `Thread t`
- `Thread t`
- `return t`
- `Thread t`
- `return t`

#### Methods / Constructors

- **ctor** `accept(creatingThread)`
- **ctor** `acquire()`
- **method** `new AtomicLong()`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(InterruptedException ignored)`
- **method** `void checkAccess(ThreadGroup g)`  
  _public_
- **method** `void checkPermission(Permission perm)`  
  _public_
- **method** `void checkPermission(Permission perm, Object context)`  
  _public_
- **method** `void createKeepAliveThread(@Nonnull Semaphore alive)`  
  _static_
- **ctor** `currentThread()`
- **method** `ThreadFactory daemon(@Nonnull String name)`  
  _static_
- **method** `ThreadFactory daemonCounted(@Nonnull String name)`  
  _static_
- **method** `void forceTimeHighResolution()`  
  _static_
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **method** `ExecutorService newCachedThreadPool(int maximumPoolSize, @Nonnull ThreadFactory threadFactory)`  
  _static_
- **ctor** `setDaemon(true)`
- **ctor** `setDaemon(false)`
- **ctor** `setDaemon(true)`
- **ctor** `setDaemon(true)`
- **ctor** `sleep(Long.MAX_VALUE)`
- **ctor** `start()`
- **ctor** `start()`
- **method** `new Thread(r, name)`
- **method** `public ThreadWatcher(Predicate<Thread> predicate, Consumer<Thread> action)`

### class `ThreadWatcher`

```java
static class ThreadWatcher extends SecurityManager
```

#### Fields

- `Consumer<Thread> action`  
  _final_
- `Thread creatingThread`
- `Predicate<Thread> predicate`  
  _final_

#### Methods / Constructors

- **ctor** `accept(creatingThread)`
- **method** `void checkAccess(ThreadGroup g)`  
  _public_
- **method** `void checkPermission(Permission perm)`  
  _public_
- **method** `void checkPermission(Permission perm, Object context)`  
  _public_
- **ctor** `currentThread()`
- **method** `public ThreadWatcher(Predicate<Thread> predicate, Consumer<Thread> action)`

