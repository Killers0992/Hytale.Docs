# component/Archetype.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/Archetype.java`

## Types

### class `Archetype`

```java
public class Archetype implements Query<ECS_TYPE> /* */
```

#### Fields

- `Component> aClass`
- `Archetype<?> archetype`
- `ComponentType[] arrayOfComponentType`
- `ComponentType[] arrayOfComponentType`
- `ComponentType[] arrayOfComponentType`
- `ComponentType[] arrayOfComponentType`
- `ComponentType[] arrayOfComponentType`
- `Component<ECS_TYPE> component`
- `?> componentType`
- `?> componentType`
- `?> componentType`
- `?> componentType`
- `?> componentType`
- `?> componentType`
- `?>[] componentTypes`
- `int count`  
  _final_
- `Archetype EMPTY`  
  _final_
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `return EMPTY`
- `ExactArchetypeQuery<ECS_TYPE> exactQuery`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int i`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `int lastSerializableIndex`
- `int len`
- `< len`
- `int maxIndex`
- `int maxIndex`
- `int minIndex`  
  _final_
- `int minIndex`
- `int minIndex`
- `int minIndex`
- `int n`
- `int newCount`
- `int newLength`
- `int oldLength`
- `int oldMaxIndex`
- `int oldMinIndex`
- `ComponentRegistry<ECS_TYPE> registry`
- `int serializableMinIndex`
- `return true`
- `return true`
- `return true`
- `return true`
- `Class<?> typeClass`

#### Methods / Constructors

- **method** `Archetype<ECS_TYPE> add(@Nonnull Archetype<ECS_TYPE> archetype, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `private Archetype(int minIndex, int count, @Nonnull ComponentType<ECS_TYPE, ?>[] componentTypes)`
- **method** `ExactArchetypeQuery<ECS_TYPE> asExactQuery()`  
  _public_
- **method** `boolean contains(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **method** `boolean contains(@Nonnull Archetype<ECS_TYPE> archetype)`  
  _public_
- **ctor** `contains(this)`
- **method** `return contains(componentType)`
- **method** `int count()`  
  _public_
- **method** `Archetype<ECS_TYPE> empty()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `new ExactArchetypeQuery(this)`
- **ctor** `for(int i = archetype.minIndex; i < archetype.componentTypes.length; i++)`
- **ctor** `for(int index = 0; index < len; index++)`
- **ctor** `for(int index = this.minIndex; index < this.componentTypes.length; index++)`
- **ctor** `for(int index = this.componentTypes.length - 1; index >= this.minIndex; index--)`
- **ctor** `for(int i = serializableMinIndex; i < arrayOfComponentType.length; i++)`
- **ctor** `for(int i = 0; i < componentTypes.length; i++)`
- **ctor** `for(int n = i + 1; n < componentTypes.length; n++)`
- **ctor** `for(ComponentType<ECS_TYPE, ?> componentType : componentTypes)`
- **ctor** `for(; maxIndex > oldMinIndex && /* 374 */ archetype.componentTypes[maxIndex] == null; maxIndex--)`
- **ctor** `for(; minIndex < oldLength && /* 388 */ arrayOfComponentType[minIndex] == null; minIndex++)`
- **ctor** `for(int i = this.minIndex; i < this.componentTypes.length; i++)`
- **method** `?> get(int index)`
- **ctor** `getClass()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **method** `int getMinIndex()`  
  _public_
- **ctor** `getRegistry()`
- **method** `Archetype<ECS_TYPE> getSerializableArchetype(@Nonnull ComponentRegistry.Data<ECS_TYPE> data)`  
  _public_
- **ctor** `getTypeClass()`
- **method** `int hashCode()`  
  _public_
- **method** `boolean hasSerializableComponents(@Nonnull ComponentRegistry.Data<ECS_TYPE> data)`  
  _public_
- **ctor** `if(componentType == null)`
- **ctor** `if(lastSerializableIndex < this.minIndex)`
- **ctor** `if(componentTypes[i] == componentTypes[n])`
- **ctor** `if(index == oldMaxIndex)`
- **ctor** `if(index == oldMinIndex)`
- **method** `new IllegalArgumentException("Archetype is already empty!")`
- **method** `boolean isEmpty()`  
  _public_
- **method** `int length()`  
  _public_
- **ctor** `max(this.componentTypes.length, components.length)`
- **ctor** `max(index + 1, archetype.componentTypes.length)`
- **ctor** `min(serializableMinIndex, i)`
- **ctor** `min(index, archetype.minIndex)`
- **method** `Archetype<ECS_TYPE> of(@Nonnull ComponentType<ECS_TYPE, ?> componentTypes)`
- **method** `Archetype<ECS_TYPE> of(@Nonnull ComponentType<ECS_TYPE, ?>... componentTypes)`
- **method** `return of(componentType)`
- **method** `Archetype<ECS_TYPE> remove(@Nonnull Archetype<ECS_TYPE> archetype, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `boolean requiresComponentType(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **ctor** `return(this.componentTypes.length == 0)`
- **ctor** `return(index < this.componentTypes.length && this.componentTypes[index] == componentType)`
- **method** `boolean test(@Nonnull Archetype<ECS_TYPE> archetype)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `void validate()`  
  _public_
- **ctor** `validate()`
- **method** `void validateComponents(@Nonnull Component<ECS_TYPE>[] components, @Nullable ComponentType<ECS_TYPE, UnknownComponents<ECS_TYPE>> ignore)`  
  _public_
- **method** `void validateComponentType(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **ctor** `validateRegistry(registry)`
- **method** `void validateRegistry(ComponentRegistry<ECS_TYPE> registry)`  
  _public_
- **ctor** `validateRegistry(registry)`

