# server/npc/corecomponents/utility/SensorValueProviderWrapper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/utility/SensorValueProviderWrapper.java`

## Types

### class `SensorValueProviderWrapper`

```java
public class SensorValueProviderWrapper extends SensorBase implements IAnnotatedComponentCollection
```

#### Fields

- `DebugSupport debugSupport`
- `ObjectArrayList<IntObjectPair<SingleDoubleParameterProvider>> doubleMappings`
- `IntObjectPair<SingleDoubleParameterProvider>[] doubleParameterProviders`  
  _final_
- `IntObjectPair<?>[] EMPTY_ARRAY`  
  _final_
- `return false`
- `return false`
- `int i`
- `ValueWrappedInfoProvider infoProvider`  
  _final_
- `ObjectArrayList<IntObjectPair<SingleIntParameterProvider>> intMappings`
- `IntObjectPair<SingleIntParameterProvider>[] intParameterProviders`  
  _final_
- `BuilderValueToParameterMapping.ValueToParameterMapping mapping`
- `MultipleParameterProvider multipleParameterProvider`  
  _final_
- `List<BuilderValueToParameterMapping.ValueToParameterMapping> parameterMappings`
- `boolean passValues`  
  _final_
- `SingleDoubleParameterProvider provider`
- `Sensor sensor`  
  _final_
- `SingleIntParameterProvider singleIntParameterProvider`
- `SingleStringParameterProvider singleStringParameterProvider`
- `int slot`
- `ObjectArrayList<IntObjectPair<SingleStringParameterProvider>> stringMappings`
- `IntObjectPair<SingleStringParameterProvider>[] stringParameterProviders`  
  _final_
- `return true`
- `return true`
- `String value`
- `int value`
- `double value`
- `ValueStore valueStore`
- `ValueStore> valueStoreComponentType`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `int componentCount()`  
  _public_
- **method** `void done()`  
  _public_
- **ctor** `done()`
- **ctor** `for(int i = 0; i < parameterMappings.size()`
- **ctor** `for(IntObjectPair<SingleStringParameterProvider> provider : this.stringParameterProviders)`
- **ctor** `for(IntObjectPair<SingleIntParameterProvider> provider : this.intParameterProviders)`
- **ctor** `for(IntObjectPair<SingleDoubleParameterProvider> provider : this.doubleParameterProviders)`
- **ctor** `get(i)`
- **ctor** `getComponent(ref, this.valueStoreComponentType)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **ctor** `getComponentType()`
- **ctor** `getDebugSupport()`
- **ctor** `getParameterMappings(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getToParameterSlot()`
- **ctor** `if(parameterMappings != null)`
- **method** `new IndexOutOfBoundsException()`
- **ctor** `isPassValues(support)`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `new MultipleParameterProvider()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `overrideDouble(value)`
- **ctor** `overrideInt(value)`
- **ctor** `overrideString(value)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `public SensorValueProviderWrapper(@Nonnull BuilderSensorValueProviderWrapper builder, @Nonnull BuilderSupport support, @Nonnull Sensor sensor)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **ctor** `setLastFailingSensor(this.sensor)`
- **method** `new SingleDoubleParameterProvider(slot)`
- **method** `new SingleIntParameterProvider(slot)`
- **method** `new SingleStringParameterProvider(slot)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **ctor** `toArray(x$0 -> new IntObjectPair[x$0])`
- **ctor** `toArray(x$0 -> new IntObjectPair[x$0])`
- **ctor** `toArray(x$0 -> new IntObjectPair[x$0])`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

