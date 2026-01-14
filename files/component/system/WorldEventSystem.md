# component/system/WorldEventSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/WorldEventSystem.java`

## Types

### class `WorldEventSystem`

```java
abstract class WorldEventSystem extends EcsEvent> /* */ extends EventSystem<EventType> /* */ implements ISystem<ECS_TYPE> /* */ implements ISystem<ECS_TYPE> /* */
```

#### Methods / Constructors

- **method** `void handle(@Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer, @Nonnull EventType paramEventType)`  
  _abstract_
- **ctor** `handle(store, commandBuffer, event)`
- **method** `void handleInternal(@Nonnull Store<ECS_TYPE> store, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer, @Nonnull EventType event)`  
  _public_
- **ctor** `super(eventType)`
- **method** `protected WorldEventSystem(@Nonnull Class<EventType> eventType)`

