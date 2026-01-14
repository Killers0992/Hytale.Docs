# event/EventRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/EventRegistry.java`

## Types

### class `EventRegistry`

```java
public class EventRegistry extends Registry<EventRegistration<?, ?>> /* */ implements IEventRegistry /* */ implements IEventRegistry /* */
```

#### Fields

- `IEventRegistry parent`  
  _final_

#### Methods / Constructors

- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **ctor** `checkPrecondition()`
- **method** `public EventRegistry(@Nonnull List<BooleanConsumer> registrations, @Nonnull BooleanSupplier precondition, String preconditionMessage, @Nonnull IEventRegistry parent)`
- **method** `IEventRegistry getParent()`  
  _private_
- **method** `EventType> register(@Nonnull EventRegistration<KeyType, EventType> evt)`
- **ctor** `register(evt)`
- **method** `EventType> register(@Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(@Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> register(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerAsync(@Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(@Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(@Nonnull EventPriority priority, Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsync(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull KeyType key, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncGlobal(@Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncGlobal(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncGlobal(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncUnhandled(@Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncUnhandled(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerAsyncUnhandled(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> function)`
- **method** `EventType> registerGlobal(@Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerGlobal(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerGlobal(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerUnhandled(@Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerUnhandled(@Nonnull EventPriority priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **method** `EventType> registerUnhandled(short priority, @Nonnull Class<? super EventType> eventClass, @Nonnull Consumer<EventType> consumer)`
- **ctor** `super(registrations, precondition, preconditionMessage, EventRegistration::new)`

