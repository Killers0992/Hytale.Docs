# event/EventBus.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/EventBus.java`

## Types

### class `EventBus`

```java
public class EventBus implements IEventBus /* */
```

#### Fields

- `Set<String> classNames`
- `return classNames`
- `IBaseEvent<?>> clazz`
- `IBaseEvent> eventClass`
- `HytaleLogger LOGGER`  
  _final_
- `?>> registry`
- `?>> registry`
- `EventType> registry`
- `EventType> registry`
- `?>> registryMap`
- `boolean timeEvents`  
  _final_

#### Methods / Constructors

- **method** `EventType> dispatchFor(@Nonnull Class<? super EventType> eventClass, KeyType key)`
- **ctor** `dispatchFor(key)`
- **ctor** `dispatchFor(key)`
- **method** `CompletableFuture<EventType>> dispatchForAsync(@Nonnull Class<? super EventType> eventClass, KeyType key)`
- **method** `public EventBus(boolean timeEvents)`
- **ctor** `forEach(EventBusRegistry::shutdown)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(eventClass)`
- **ctor** `get(eventClass)`
- **method** `EventType> getAsyncRegistry(@Nonnull Class<? super EventType> eventClass)`
- **method** `IBaseEvent<?>>> getRegisteredEventClasses()`
- **method** `Set<String> getRegisteredEventClassNames()`  
  _public_
- **method** `?> getRegistry(@Nonnull String eventName)`
- **ctor** `getRegistry(clazz)`
- **method** `?> getRegistry(@Nonnull Class<? super EventType> eventClass)`
- **method** `?> getSyncRegistry(@Nonnull Class<? super EventType> eventClass)`
- **ctor** `if(this.timeEvents)`
- **method** `EventType> register(@Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(@Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(short priority, @Nonnull Class<? super EventType> eventClass, @Nullable KeyType key, @Nonnull Consumer<EventType> consumer)`
- **ctor** `register(priority, key, consumer)`
- **method** `EventType> registerAsync(@Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(short priority, Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(@Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(@Nonnull EventPriority priority, Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(short priority, @Nonnull Class<? super EventType> eventClass, @Nullable KeyType key, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **ctor** `registerAsync(priority, key, function)`
- **method** `EventType> registerAsyncGlobal(@Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncGlobal(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncGlobal(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **ctor** `registerAsyncGlobal(priority, function)`
- **method** `EventType> registerAsyncUnhandled(@Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncUnhandled(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncUnhandled(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **ctor** `registerAsyncUnhandled(priority, function)`
- **method** `EventType> registerGlobal(@Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerGlobal(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerGlobal(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **ctor** `registerGlobal(priority, consumer)`
- **method** `EventType> registerUnhandled(@Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerUnhandled(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerUnhandled(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **ctor** `registerUnhandled(priority, consumer)`
- **ctor** `setTimeEvents(true)`
- **ctor** `setTimeEvents(true)`
- **method** `void shutdown()`  
  _public_

