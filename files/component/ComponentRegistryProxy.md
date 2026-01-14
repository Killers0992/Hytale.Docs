# component/ComponentRegistryProxy.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/ComponentRegistryProxy.java`

## Types

### class `ComponentRegistryProxy`

```java
public class ComponentRegistryProxy implements IComponentRegistry<ECS_TYPE> /* */
```

#### Fields

- `return componentType`
- `return componentType`
- `return eventType`
- `return eventType`
- `ComponentRegistry<ECS_TYPE> registry`  
  _final_
- `ISystem<ECS_TYPE>> systemClass`
- `ISystem<ECS_TYPE>> systemClass`
- `return systemGroup`
- `return systemType`
- `List<BooleanConsumer> unregister`  
  _final_

#### Methods / Constructors

- **method** `public ComponentRegistryProxy(List<BooleanConsumer> registrations, ComponentRegistry<ECS_TYPE> registry)`
- **ctor** `getClass()`
- **ctor** `getClass()`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull Supplier<T> supplier)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec, boolean skipValidation)`
- **method** `T> registerComponentType(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `T> registerEntityEventType(@Nonnull Class<? super T> eventTypeClass)`
- **method** `T> registerEntityEventType(@Nonnull EntityEventType<ECS_TYPE, T> eventType)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nonnull Supplier<T> supplier)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec)`
- **method** `T> registerResourceType(@Nonnull ResourceType<ECS_TYPE, T> componentType)`
- **method** `ECS_TYPE>> registerSpatialResource(@Nonnull Supplier<SpatialStructure<Ref<ECS_TYPE>>> supplier)`
- **method** `void registerSystem(@Nonnull ISystem<ECS_TYPE> system)`  
  _public_
- **ctor** `registerSystem(system)`
- **method** `void registerSystem(@Nonnull ISystem<ECS_TYPE> system, boolean bypassClassCheck)`  
  _public_
- **ctor** `registerSystem(system, bypassClassCheck)`
- **method** `SystemGroup<ECS_TYPE> registerSystemGroup()`  
  _public_
- **method** `SystemGroup<ECS_TYPE> registerSystemGroup(@Nonnull SystemGroup<ECS_TYPE> systemGroup)`  
  _private_
- **method** `T> registerSystemType(@Nonnull Class<? super T> systemTypeClass)`
- **method** `T> registerSystemType(@Nonnull SystemType<ECS_TYPE, T> systemType)`
- **method** `T> registerWorldEventType(@Nonnull Class<? super T> eventTypeClass)`
- **method** `T> registerWorldEventType(@Nonnull WorldEventType<ECS_TYPE, T> eventType)`
- **method** `void shutdown()`  
  _public_
- **ctor** `unregisterComponent(componentType)`
- **ctor** `unregisterEntityEventType(eventType)`
- **ctor** `unregisterResource(componentType)`
- **ctor** `unregisterSystem(systemClass)`
- **ctor** `unregisterSystem(systemClass)`
- **ctor** `unregisterSystemGroup(systemGroup)`
- **ctor** `unregisterSystemType(systemType)`
- **ctor** `unregisterWorldEventType(eventType)`

