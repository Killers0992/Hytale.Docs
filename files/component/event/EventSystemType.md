# component/event/EventSystemType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/event/EventSystemType.java`

## Types

### class `EventSystemType`

```java
abstract class EventSystemType extends EcsEvent, SYSTEM_TYPE extends EventSystem<Event> & ISystem<ECS_TYPE>> /* */ extends SystemType<ECS_TYPE, SYSTEM_TYPE> /* */
```

#### Fields

- `Class<Event> eClass`  
  _final_
- `EventSystem<?> eventSystem`
- `return false`
- `return false`

#### Methods / Constructors

- **method** `protected EventSystemType(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull Class<? super SYSTEM_TYPE> tClass, @Nonnull Class<Event> eClass, int index)`
- **method** `Class<Event> getEventClass()`  
  _public_
- **ctor** `if(system instanceof EventSystem)`
- **method** `boolean isType(@Nonnull ISystem<ECS_TYPE> system)`  
  _public_
- **ctor** `super(registry, tClass, index)`

