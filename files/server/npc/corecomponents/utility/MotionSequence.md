# server/npc/corecomponents/utility/MotionSequence.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/MotionSequence.java`

## Types

### class `MotionSequence`

```java
abstract class MotionSequence extends Motion> /* */ extends MotionBase /* */ implements IAnnotatedComponentCollection /* */ implements IAnnotatedComponentCollection /* */
```

#### Fields

- `T activeMotion`  
  _protected_
- `T currentActiveMotion`
- `return false`
- `return false`
- `boolean finished`  
  _protected_
- `int i`
- `int index`  
  _protected_
- `boolean looped`  
  _final_
- `boolean restartOnActivate`  
  _final_
- `T[] steps`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `activate(ref, role, componentAccessor)`
- **ctor** `activateNext(ref, this.index + 1, role, componentAccessor)`
- **ctor** `activateNext(ref, 0, role, componentAccessor)`
- **method** `void activateNext(@Nonnull Ref<EntityStore> ref, int newIndex, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `clear()`
- **method** `int componentCount()`  
  _public_
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Steering desiredSteering, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `deactivate(ref, role, componentAccessor)`
- **method** `void deactivate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `deactivate(ref, role, componentAccessor)`
- **ctor** `deactivate(ref, role, componentAccessor)`
- **ctor** `deactivate(ref, role, componentAccessor)`
- **ctor** `doActivate(ref, role, componentAccessor)`
- **method** `void doActivate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **ctor** `doActivate(ref, role, componentAccessor)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(T step : this.steps)`
- **ctor** `for(int i = 0; i < this.steps.length; i++)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `if(this.restartOnActivate)`
- **ctor** `if(this.finished)`
- **ctor** `if(this.activeMotion != null)`
- **ctor** `if(this.finished)`
- **ctor** `if(this.index + 1 < this.steps.length)`
- **method** `else if(this.looped)`
- **method** `new IllegalArgumentException("Motion sequence must have steps!")`
- **ctor** `isLooped()`
- **ctor** `isRestartOnActivate()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `public MotionSequence(@Nonnull BuilderMotionSequence<T> builder, T[] steps)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **ctor** `requireNonNull(this.activeMotion, "Active motion not set")`
- **ctor** `requireNonNull(this.activeMotion, "Active motion must not be null")`
- **ctor** `restart()`
- **ctor** `restart()`
- **method** `void restart()`  
  _public_
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, i)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`
- **ctor** `while(this.activeMotion != currentActiveMotion)`

