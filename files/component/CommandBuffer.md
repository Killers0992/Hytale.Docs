# component/CommandBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/CommandBuffer.java`

## Types

### class `CommandBuffer`

```java
public class CommandBuffer implements ComponentAccessor<ECS_TYPE> /* */
```

#### Fields

- `boolean areAssertionsEnabled`
- `assert areAssertionsEnabled`
- `Ref[] arrayOfRef`
- `T component`
- `return component`
- `T component`
- `return component`
- `CommandBuffer<ECS_TYPE> forkedBuffer`
- `return forkedBuffer`
- `int i`
- `int i`
- `T newComponent`
- `return newComponent`
- `CommandBuffer<ECS_TYPE> parentBuffer`  
  _private_
- `Deque<Consumer<Store<ECS_TYPE>>> queue`  
  _final_
- `Ref<ECS_TYPE> ref`
- `return ref`
- `return ref`
- `Throwable source`
- `Throwable source`
- `Throwable source`
- `Store<ECS_TYPE> store`  
  _final_
- `return target`
- `return target`
- `Thread thread`  
  _private_
- `Ref<ECS_TYPE> trackedRef`  
  _private_
- `boolean trackedRefRemoved`  
  _private_
- `return true`
- `boolean wasRemoved`
- `return wasRemoved`

#### Methods / Constructors

- **ctor** `__internal_getArchetype(ref)`
- **ctor** `__internal_getComponent(ref, componentType)`
- **ctor** `__internal_getComponent(ref, componentType)`
- **ctor** `__internal_getResource(resourceType)`
- **ctor** `add(consumer)`
- **ctor** `addComponent(ref, componentType, newComponent)`
- **method** `T addComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `addComponent(ref, componentType, component)`
- **method** `void addComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `addComponent(ref, componentType, component)`
- **method** `Ref<ECS_TYPE>[] addEntities(@Nonnull Holder<ECS_TYPE>[] holders, @Nonnull AddReason reason)`  
  _public_
- **method** `void addEntities(@Nonnull Holder<ECS_TYPE>[] holders, int holderStart, @Nonnull Ref<ECS_TYPE>[] refs, int refStart, int length, @Nonnull AddReason reason)`  
  _public_
- **method** `Ref<ECS_TYPE> addEntity(@Nonnull Holder<ECS_TYPE> holder, @Nonnull AddReason reason)`  
  _public_
- **method** `Ref<ECS_TYPE> addEntity(@Nonnull Holder<ECS_TYPE> holder, @Nonnull Ref<ECS_TYPE> ref, @Nonnull AddReason reason)`  
  _public_
- **method** `new AssertionError("setThread should only be called when assertions are enabled!")`
- **method** `new AssertionError("CommandBuffer must be empty when returned to store!")`
- **method** `protected CommandBuffer(@Nonnull Store<ECS_TYPE> store)`
- **method** `void consume()`
- **method** `boolean consumeWasTrackedRefRemoved()`
- **method** `Holder<ECS_TYPE> copyEntity(@Nonnull Ref<ECS_TYPE> ref, @Nonnull Holder<ECS_TYPE> target)`  
  _public_
- **ctor** `createComponent(componentType)`
- **ctor** `createComponent(componentType)`
- **ctor** `currentThread()`
- **method** `T ensureAndGetComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `void ensureComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `ensureComponent(ref, componentType)`
- **ctor** `for(int i = 0; i < holders.length; i++)`
- **ctor** `for(int i = refStart; i < refStart + length; i++)`
- **ctor** `for(; !this.queue.isEmpty()`
- **ctor** `for(; !this.queue.isEmpty()`
- **method** `CommandBuffer<ECS_TYPE> fork()`  
  _public_
- **method** `Archetype<ECS_TYPE> getArchetype(@Nonnull Ref<ECS_TYPE> ref)`  
  _public_
- **method** `T getComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `ECS_TYPE getExternalData()`  
  _public_
- **ctor** `getExternalData()`
- **method** `T getResource(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `Store<ECS_TYPE> getStore()`  
  _public_
- **ctor** `if(this.parentBuffer != null)`
- **ctor** `if(this.parentBuffer != null)`
- **ctor** `if(this.parentBuffer != null)`
- **ctor** `if(this.parentBuffer != null)`
- **method** `new IllegalArgumentException("EntityReference is already in use!")`
- **method** `new IllegalArgumentException("EntityReference is not for the correct store!")`
- **method** `new IllegalStateException("Not tracking any ref!")`
- **ctor** `internal_invoke(this, ref, param)`
- **ctor** `internal_invoke(this, systemType, ref, param)`
- **ctor** `internal_invoke(this, param)`
- **ctor** `internal_invoke(this, systemType, param)`
- **method** `void invoke(@Nonnull Ref<ECS_TYPE> ref, @Nonnull Event param)`
- **method** `void invoke(@Nonnull EntityEventType<ECS_TYPE, Event> systemType, @Nonnull Ref<ECS_TYPE> ref, @Nonnull Event param)`
- **method** `void invoke(@Nonnull Event param)`
- **method** `void invoke(@Nonnull WorldEventType<ECS_TYPE, Event> systemType, @Nonnull Event param)`
- **method** `void mergeParallel(@Nonnull CommandBuffer<ECS_TYPE> commandBuffer)`  
  _public_
- **method** `void putComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `putComponent(ref, componentType, component)`
- **method** `void removeComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `removeComponent(ref, componentType)`
- **method** `void removeEntity(@Nonnull Ref<ECS_TYPE> ref, @Nonnull RemoveReason reason)`  
  _public_
- **method** `Holder<ECS_TYPE> removeEntity(@Nonnull Ref<ECS_TYPE> ref, @Nonnull Holder<ECS_TYPE> target, @Nonnull RemoveReason reason)`  
  _public_
- **method** `void replaceComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `replaceComponent(ref, componentType, component)`
- **method** `void run(@Nonnull Consumer<Store<ECS_TYPE>> consumer)`  
  _public_
- **method** `assert setThread()`
- **method** `boolean setThread()`  
  _public_
- **ctor** `storeCommandBuffer(this)`
- **ctor** `storeCommandBuffer(this)`
- **ctor** `takeCommandBuffer()`
- **ctor** `testRemovedTracked(ref)`
- **ctor** `testRemovedTracked(ref)`
- **ctor** `testRemovedTracked(ref)`
- **method** `void testRemovedTracked(@Nonnull Ref<ECS_TYPE> ref)`  
  _private_
- **ctor** `testRemovedTracked(ref)`
- **method** `new Throwable()`
- **method** `new Throwable()`
- **method** `new Throwable()`
- **method** `void track(@Nonnull Ref<ECS_TYPE> ref)`
- **method** `void tryRemoveComponent(@Nonnull Ref<ECS_TYPE> ref, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `tryRemoveComponent(ref, componentType)`
- **method** `void tryRemoveEntity(@Nonnull Ref<ECS_TYPE> ref, @Nonnull RemoveReason reason)`  
  _public_
- **method** `void validateEmpty()`  
  _public_

