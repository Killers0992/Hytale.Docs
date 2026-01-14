# server/core/util/concurrent/ThreadUtil$ThreadWatcher.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/concurrent/ThreadUtil$ThreadWatcher.java`

## Types

### class `ThreadWatcher`

```java
class ThreadWatcher extends SecurityManager /* */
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

