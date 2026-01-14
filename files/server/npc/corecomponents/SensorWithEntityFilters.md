# server/npc/corecomponents/SensorWithEntityFilters.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/SensorWithEntityFilters.java`

## Types

### class `SensorWithEntityFilters`

```java
abstract class SensorWithEntityFilters extends SensorBase /* */ implements IAnnotatedComponentCollection /* */ implements IAnnotatedComponentCollection /* */
```

#### Fields

- `return false`
- `IEntityFilter[] filters`  
  _final_
- `int i`
- `return true`

#### Methods / Constructors

- **method** `int componentCount()`  
  _public_
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(int i = 0; i < this.filters.length; i++)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `boolean matchesFilters(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `prioritiseFilters(this.filters)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `public SensorWithEntityFilters(@Nonnull BuilderSensorBase builderSensorBase, @Nonnull IEntityFilter[] filters)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **ctor** `setContext(this, i)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **ctor** `super(builderSensorBase)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

