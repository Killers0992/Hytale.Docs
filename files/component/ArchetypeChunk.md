# component/ArchetypeChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/ArchetypeChunk.java`

## Types

### class `ArchetypeChunk`

```java
public class ArchetypeChunk
```

#### Fields

- `Archetype<ECS_TYPE> archetype`  
  _final_
- `Component[] arrayOfComponent`
- `Component[] arrayOfComponent`
- `Component[] arrayOfComponent`
- `Component[] arrayOfComponent`
- `Component[] arrayOfComponent`
- `Component<ECS_TYPE> component`
- `Component<ECS_TYPE> component`
- `Component<ECS_TYPE>[] componentArr`
- `Component<ECS_TYPE>[][] components`  
  _protected_
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `Component<ECS_TYPE>> componentType`
- `int componentTypeIndex`
- `int componentTypeIndex`
- `int componentTypeIndex`
- `int componentTypeIndex`
- `int componentTypeIndex`
- `int componentTypeIndex`
- `ArchetypeChunk[] EMPTY_ARRAY`  
  _final_
- `int entitiesSize`  
  _protected_
- `int entityIndex`
- `return entityIndex`
- `int entityIndex`
- `int entityIndex`
- `int firstTransfered`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int j`
- `int j`
- `int lastIndex`
- `int lastIndex`
- `int lastTransfered`
- `int newEntityIndex`
- `int newEntityIndex`
- `int newLength`
- `int newSize`
- `return null`
- `int oldLength`
- `Ref<ECS_TYPE> ref`
- `Ref<ECS_TYPE> ref`
- `Ref<ECS_TYPE> ref`
- `Ref<ECS_TYPE>[] refs`  
  _protected_
- `Archetype<ECS_TYPE> serializableArchetype`
- `Store<ECS_TYPE> store`  
  _final_
- `return target`
- `return target`
- `return target`
- `int x`

#### Methods / Constructors

- **ctor** `accept(tempInternalEntityHolder)`
- **ctor** `accept(newEntityIndex, ref)`
- **ctor** `accept(tempInternalEntityHolder)`
- **ctor** `accept(newEntityIndex, ref)`
- **method** `int addEntity(@Nonnull Ref<ECS_TYPE> ref, @Nonnull Holder<ECS_TYPE> holder)`  
  _public_
- **ctor** `addEntity(ref, tempInternalEntityHolder)`
- **ctor** `addEntity(ref, tempInternalEntityHolder)`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **method** `void appendDump(@Nonnull String prefix, @Nonnull StringBuilder sb)`  
  _public_
- **method** `public ArchetypeChunk(@Nonnull Store<ECS_TYPE> store, @Nonnull Archetype<ECS_TYPE> archetype)`
- **ctor** `clone()`
- **ctor** `cloneSerializable()`
- **method** `Holder<ECS_TYPE> copyEntity(int entityIndex, @Nonnull Holder<ECS_TYPE> target)`  
  _public_
- **ctor** `copyOf(this.refs, newLength)`
- **ctor** `copyOf(this.components[componentTypeIndex], newLength)`
- **method** `Holder<ECS_TYPE> copySerializableEntity(@Nonnull ComponentRegistry.Data<ECS_TYPE> data, int entityIndex, @Nonnull Holder<ECS_TYPE> target)`  
  _public_
- **method** `ArchetypeChunk<ECS_TYPE>[] emptyArray()`
- **ctor** `fillEmptyIndex(entityIndex, lastIndex)`
- **ctor** `fillEmptyIndex(i, lastIndex)`
- **method** `void fillEmptyIndex(int entityIndex, int lastIndex)`  
  _protected_
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `for(int j = this.archetype.getMinIndex()`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `for(int i = serializableArchetype.getMinIndex()`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `for(int j = this.archetype.getMinIndex()`
- **ctor** `for(int entityIndex = 0; entityIndex < this.entitiesSize; entityIndex++)`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `for(int entityIndex = 0; entityIndex < this.entitiesSize; entityIndex++)`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `for(int i = firstTransfered; i <= lastTransfered; i++)`
- **ctor** `for(int i = this.archetype.getMinIndex()`
- **ctor** `for(int i = 0; i < this.entitiesSize; i++)`
- **ctor** `for(int x = this.archetype.getMinIndex()`
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(x)`
- **method** `Archetype<ECS_TYPE> getArchetype()`  
  _public_
- **method** `T getComponent(int index, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **method** `Ref<ECS_TYPE> getReferenceTo(int index)`  
  _public_
- **ctor** `getSerializableArchetype(data)`
- **ctor** `grow(entityIndex)`
- **ctor** `if(index < 0 || index >= this.entitiesSize)`
- **ctor** `if(index < 0 || index >= this.entitiesSize)`
- **ctor** `if(oldLength <= entityIndex)`
- **ctor** `if(componentType != null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(firstTransfered == Integer.MIN_VALUE)`
- **ctor** `if(componentType != null)`
- **ctor** `if(firstTransfered != Integer.MIN_VALUE)`
- **ctor** `if(lastTransfered == this.entitiesSize - 1)`
- **ctor** `if(this.refs[i] == null)`
- **ctor** `if(componentType != null)`
- **ctor** `if(componentType != null)`
- **method** `new IllegalArgumentException("EntityHolder is not for this archetype chunk!")`
- **method** `new IndexOutOfBoundsException(index)`
- **method** `new IndexOutOfBoundsException(index)`
- **method** `new IndexOutOfBoundsException(index)`
- **method** `new IndexOutOfBoundsException(entityIndex)`
- **method** `new IndexOutOfBoundsException(entityIndex)`
- **method** `new IndexOutOfBoundsException(entityIndex)`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **method** `Holder<ECS_TYPE> removeEntity(int entityIndex, @Nonnull Holder<ECS_TYPE> target)`  
  _public_
- **method** `void setComponent(int index, @Nonnull ComponentType<ECS_TYPE, T> componentType, @Nonnull T component)`
- **ctor** `setEntityChunkIndex(ref, entityIndex)`
- **method** `int size()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `void transferSomeTo(@Nonnull Holder<ECS_TYPE> tempInternalEntityHolder, @Nonnull ArchetypeChunk<ECS_TYPE> chunk, @Nonnull IntPredicate shouldTransfer, @Nonnull Consumer<Holder<ECS_TYPE>> modification, @Nonnull IntObjectConsumer<Ref<ECS_TYPE>> referenceConsumer)`  
  _public_
- **method** `void transferTo(@Nonnull Holder<ECS_TYPE> tempInternalEntityHolder, @Nonnull ArchetypeChunk<ECS_TYPE> chunk, @Nonnull Consumer<Holder<ECS_TYPE>> modification, @Nonnull IntObjectConsumer<Ref<ECS_TYPE>> referenceConsumer)`  
  _public_

