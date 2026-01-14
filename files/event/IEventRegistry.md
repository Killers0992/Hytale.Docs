# event/IEventRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/event/IEventRegistry.java`
- **Package:** `com.hypixel.hytale.event`

## Imports

- `java.util.concurrent.CompletableFuture`
- `java.util.function.Consumer`
- `java.util.function.Function`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `IEventRegistry`

```java
public interface IEventRegistry
```

#### Methods / Constructors

- **method** `EventType> register(@Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> register(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> register(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> register(@Nonnull Class<? super EventType> paramClass, @Nonnull KeyType paramKeyType, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> register(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull KeyType paramKeyType, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> register(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull KeyType paramKeyType, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerAsync(@Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsync(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsync(short paramShort, Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsync(@Nonnull Class<? super EventType> paramClass, @Nonnull KeyType paramKeyType, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsync(@Nonnull EventPriority paramEventPriority, Class<? super EventType> paramClass, @Nonnull KeyType paramKeyType, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsync(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull KeyType paramKeyType, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsyncGlobal(@Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsyncGlobal(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsyncGlobal(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsyncUnhandled(@Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsyncUnhandled(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerAsyncUnhandled(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull Function<CompletableFuture<EventType>, CompletableFuture<EventType>> paramFunction)`
- **method** `EventType> registerGlobal(@Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerGlobal(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerGlobal(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerUnhandled(@Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerUnhandled(@Nonnull EventPriority paramEventPriority, @Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`
- **method** `EventType> registerUnhandled(short paramShort, @Nonnull Class<? super EventType> paramClass, @Nonnull Consumer<EventType> paramConsumer)`

