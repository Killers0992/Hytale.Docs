# server/core/task/TaskRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/task/TaskRegistry.java`

## Types

### class `TaskRegistry`

```java
public class TaskRegistry extends Registry<TaskRegistration> /* */
```

#### Methods / Constructors

- **method** `TaskRegistration registerTask(@Nonnull CompletableFuture<Void> task)`  
  _public_
- **method** `TaskRegistration registerTask(@Nonnull ScheduledFuture<Void> task)`  
  _public_
- **ctor** `super(registrations, precondition, preconditionMessage, TaskRegistration::new)`
- **method** `public TaskRegistry(@Nonnull List<BooleanConsumer> registrations, BooleanSupplier precondition, String preconditionMessage)`

