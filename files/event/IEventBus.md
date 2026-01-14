# event/IEventBus.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/IEventBus.java`

## Types

### interface `IEventBus`

```java
public interface IEventBus extends IEventRegistry /* */
```

#### Methods / Constructors

- **method** `EventType dispatch(@Nonnull Class<EventType> eventClass)`
- **ctor** `dispatch(null)`
- **ctor** `dispatch(null)`
- **method** `CompletableFuture<EventType> dispatchAsync(@Nonnull Class<EventType> eventClass)`
- **method** `EventType> dispatchFor(@Nonnull Class<? super EventType> eventClass)`
- **method** `return dispatchFor(eventClass, null)`
- **method** `EventType> dispatchFor(@Nonnull Class<? super EventType> paramClass, @Nullable KeyType paramKeyType)`
- **method** `CompletableFuture<EventType>> dispatchForAsync(@Nonnull Class<? super EventType> eventClass)`
- **method** `return dispatchForAsync(eventClass, null)`
- **method** `CompletableFuture<EventType>> dispatchForAsync(@Nonnull Class<? super EventType> paramClass, @Nullable KeyType paramKeyType)`

