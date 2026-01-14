# component/Holder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/Holder.java`

## Types

### class `Holder`

```java
public class Holder
```

#### Fields

- `Archetype<ECS_TYPE> archetype`  
  _private_
- `Component[] arrayOfComponent`
- `ComponentType[] arrayOfComponentType`
- `Codec<Component<ECS_TYPE>> codec`
- `T component`
- `Component<ECS_TYPE> component`
- `Component<ECS_TYPE> component`
- `Component<ECS_TYPE> component`
- `Component<ECS_TYPE> component`
- `Component<ECS_TYPE>> componentChange`
- `Codec<Component<ECS_TYPE>> componentCodec`
- `String componentId`
- `Component<ECS_TYPE>[] components`  
  _private_
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `DataChange dataChange`
- `Component<ECS_TYPE> decodedComponent`
- `Holder<?>[] EMPTY_ARRAY`  
  _final_
- `boolean ensureValidComponents`  
  _private_
- `ExtraInfo extraInfo`
- `return false`
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int i`
- `int index`
- `int index`
- `int j`
- `int j`
- `StampedLock lock`  
  _final_
- `int newLength`
- `return null`
- `TempUnknownComponent> object2ObjectOpenHashMap`
- `ComponentRegistry<ECS_TYPE> registry`  
  _final_
- `ComponentRegistry<ECS_TYPE> registry`
- `int result`
- `return result`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `TempUnknownComponent tempUnknownComponent`
- `Holder<?> that`
- `long thatStamp`
- `return true`
- `return true`
- `Component<ECS_TYPE>> type`
- `UnknownComponents<ECS_TYPE> unknownComponents`
- `UnknownComponents<ECS_TYPE> unknownComponents`
- `UnknownComponents<ECS_TYPE> unknownComponents`
- `UnknownComponents<ECS_TYPE> unknownComponents`
- `UnknownComponents<ECS_TYPE>> unknownComponentType`
- `UnknownComponents<ECS_TYPE>> unknownComponentType`
- `UnknownComponents<ECS_TYPE>> unknownComponentType`

#### Methods / Constructors

- **method** `void _internal_init(@Nonnull Archetype<ECS_TYPE> archetype, @Nonnull Component<ECS_TYPE>[] components, @Nonnull ComponentType<ECS_TYPE, UnknownComponents<ECS_TYPE>> unknownComponentType)`  
  _public_
- **ctor** `add(this.archetype, componentType)`
- **method** `void addComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `addComponent(componentType, component)`
- **ctor** `addComponent(componentId, component, componentCodec)`
- **ctor** `addComponent0(componentType, component)`
- **ctor** `addComponent0(componentType, component)`
- **method** `void addComponent0(@Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `addComponent0(componentType, component)`
- **ctor** `addComponent0(unknownComponentType, unknownComponents)`
- **method** `Holder<ECS_TYPE> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `copyOf(this.components, size)`
- **ctor** `copyOf(this.components, newLength)`
- **ctor** `copyOf(arrayOfComponentType, i + 1)`
- **ctor** `copyOf(this.components, j + 1)`
- **ctor** `copyOf(arrayOfComponentType, i + 1)`
- **ctor** `copyOf(this.components, index + 1)`
- **ctor** `copyOf(arrayOfComponentType, i + 1)`
- **ctor** `copyOf(this.components, j + 1)`
- **ctor** `copyOf(arrayOfComponentType, i + 1)`
- **ctor** `copyOf(this.components, index + 1)`
- **ctor** `createComponent(componentType)`
- **method** `Component<ECS_TYPE>> createComponentsMap(@Nonnull ComponentRegistry.Data<ECS_TYPE> data)`
- **ctor** `empty()`
- **method** `Holder<T>[] emptyArray()`
- **ctor** `emptyMap()`
- **method** `T ensureAndGetComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `void ensureComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `ensureComponent(componentType)`
- **method** `Component<ECS_TYPE>[] ensureComponentsSize(int size)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < newData.getDataChangeCount()`
- **ctor** `for(int i = 0; i < this.components.length; i++)`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `get()`
- **ctor** `get(i)`
- **method** `Archetype<ECS_TYPE> getArchetype()`  
  _public_
- **method** `return getComponent(componentType)`
- **method** `T getComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `getComponentId(componentType)`
- **ctor** `getComponentId(componentType)`
- **ctor** `getComponentType()`
- **ctor** `getDataChange(i)`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getRegistry()`
- **ctor** `getUnknownComponentType()`
- **ctor** `getUnknownComponentType()`
- **ctor** `getUnknownComponentType()`
- **ctor** `getValue()`
- **method** `int hashCode()`  
  _public_
- **method** `boolean hasSerializableComponents(@Nonnull ComponentRegistry.Data<ECS_TYPE> data)`  
  _public_
- **ctor** `hasSerializableComponents(data)`
- **ctor** `Holder()`
- **ctor** `Holder(@Nonnull ComponentRegistry<ECS_TYPE> registry)`
- **ctor** `Holder(@Nonnull ComponentRegistry<ECS_TYPE> registry, @Nonnull Archetype<ECS_TYPE> archetype, @Nonnull Component<ECS_TYPE>[] components)`
- **ctor** `if(this.components == null)`
- **ctor** `if(this.components.length < newLength)`
- **ctor** `if(dataChange instanceof ComponentChange)`
- **ctor** `if(componentCodec != null)`
- **ctor** `if(componentCodec != null)`
- **ctor** `if(unknownComponents != null)`
- **ctor** `if(type == null)`
- **ctor** `if(arrayOfComponentType.length <= i)`
- **ctor** `if(this.components.length <= j)`
- **ctor** `if(arrayOfComponentType.length <= i)`
- **ctor** `if(this.components.length <= index)`
- **ctor** `if(component instanceof TempUnknownComponent)`
- **ctor** `if(unknownComponents == null)`
- **ctor** `if(arrayOfComponentType.length <= i)`
- **ctor** `if(this.components.length <= j)`
- **ctor** `if(arrayOfComponentType.length <= i)`
- **ctor** `if(this.components.length <= index)`
- **ctor** `if(componentType == unknownComponentType)`
- **ctor** `init(archetype, components)`
- **method** `void init(@Nonnull Archetype<ECS_TYPE> archetype, @Nonnull Component<ECS_TYPE>[] components)`  
  _public_
- **ctor** `length()`
- **ctor** `length()`
- **method** `void loadComponentsMap(@Nonnull ComponentRegistry.Data<ECS_TYPE> data, @Nonnull Map<String, Component<ECS_TYPE>> map)`
- **ctor** `logOrThrowValidatorExceptions(UnknownComponents.LOGGER)`
- **method** `void putComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `remove(this.archetype, componentType)`
- **ctor** `remove(this.archetype, componentType)`
- **ctor** `remove("Unknown")`
- **method** `void removeComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `removeComponent(componentType)`
- **ctor** `removeComponent(componentId, componentCodec)`
- **method** `void replaceComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `replaceComponent(componentType, component)`
- **method** `new StampedLock()`
- **method** `String toString()`  
  _public_
- **method** `boolean tryRemoveComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `new UnknownComponents()`
- **method** `new UnknownComponents()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(thatStamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **method** `void updateData(@Nonnull ComponentRegistry.Data<ECS_TYPE> oldData, @Nonnull ComponentRegistry.Data<ECS_TYPE> newData)`  
  _public_
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validateComponents(components, null)`
- **ctor** `validateComponents(components, unknownComponentType)`
- **ctor** `validateComponentType(componentType)`
- **ctor** `validateComponentType(componentType)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

