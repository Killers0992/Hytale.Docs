# component/system/EntityEventSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/EntityEventSystem.java`

## Types

### class `EntityEventSystem`

```java
abstract class EntityEventSystem extends EcsEvent> /* */ extends EventSystem<EventType> /* */ implements QuerySystem<ECS_TYPE> /* */ implements QuerySystem<ECS_TYPE> /* */
```

#### Methods / Constructors

- **method** `protected EntityEventSystem(@Nonnull Class<EventType> eventType)`
- **method** `void handle(int paramInt, @Nonnull ArchetypeChunk<ECS_TYPE> paramArchetypeChunk, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer, @Nonnull EventType paramEventType)`  
  _abstract_
- **ctor** `handle(index, archetypeChunk, store, commandBuffer, event)`
- **method** `void handleInternal(int index, @Nonnull ArchetypeChunk<ECS_TYPE> archetypeChunk, @Nonnull Store<ECS_TYPE> store, @Nonnull CommandBuffer<ECS_TYPE> commandBuffer, @Nonnull EventType event)`  
  _public_
- **ctor** `super(eventType)`

