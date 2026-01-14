# component/ComponentRegistry$Data.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/ComponentRegistry$Data.java`

## Types

### class `Data`

```java
public class Data
```

#### Fields

- `Codec<Component<ECS_TYPE>>> codecMap`
- `Codec<Component<ECS_TYPE>>> codecMap`
- `Component<ECS_TYPE>>[] componentCodecs`
- `String[] componentIds`  
  _final_
- `Object2IntMap<String> componentIdToIndex`  
  _final_
- `int componentSize`  
  _final_
- `Component<ECS_TYPE>>[] componentSuppliers`
- `Component<ECS_TYPE>>[] componentTypes`
- `Data<?> data`
- `DataChange[] dataChanges`  
  _final_
- `BuilderCodec<Holder<ECS_TYPE>> entityCodec`  
  _final_
- `return false`
- `Codec<Component<ECS_TYPE>>> function`
- `int i`
- `int i`
- `int i`
- `int index`
- `int index`
- `return null`
- `return null`
- `return null`
- `ComponentRegistry<ECS_TYPE> registry`  
  _final_
- `Resource<ECS_TYPE>>[] resourceCodecs`
- `String[] resourceIds`  
  _final_
- `Object2IntMap<String> resourceIdToIndex`  
  _final_
- `int resourceSize`  
  _final_
- `Resource<ECS_TYPE>>[] resourceSuppliers`
- `Resource<ECS_TYPE>>[] resourceTypes`
- `ISystem<ECS_TYPE>[] sortedSystems`  
  _final_
- `int systemIndex`
- `return systemIndex`
- `int systemSize`  
  _final_
- `ISystem<ECS_TYPE>>> systemTypeClassToIndex`
- `int systemTypeClassToIndexInt`
- `ISystem<ECS_TYPE>>[] systemTypes`
- `int systemTypeSize`  
  _final_
- `BitSet[] systemTypeToSystemIndex`  
  _final_
- `return true`
- `int version`  
  _final_

#### Methods / Constructors

- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **method** `void appendDump(@Nonnull String prefix, @Nonnull StringBuilder sb)`  
  _public_
- **ctor** `build()`
- **ctor** `copyOf(registry.componentIds, this.componentSize)`
- **ctor** `copyOf(registry.componentCodecs, this.componentSize)`
- **ctor** `copyOf(registry.componentSuppliers, this.componentSize)`
- **ctor** `copyOf(registry.componentTypes, this.componentSize)`
- **ctor** `copyOf(registry.resourceIds, this.resourceSize)`
- **ctor** `copyOf(registry.resourceCodecs, this.resourceSize)`
- **ctor** `copyOf(registry.resourceSuppliers, this.resourceSize)`
- **ctor** `copyOf(registry.resourceTypes, this.resourceSize)`
- **ctor** `copyOf(registry.systemTypes, this.systemTypeSize)`
- **ctor** `copyOf(registry.systemTypeToSystemIndex, this.systemTypeSize)`
- **ctor** `copyOf(registry.sortedSystems, this.systemSize)`
- **ctor** `createCodec()`
- **ctor** `createCodec()`
- **method** `BuilderCodec<Holder<ECS_TYPE>> createCodec()`  
  _private_
- **method** `T createComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `T createResource(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `private Data(@Nonnull ComponentRegistry<ECS_TYPE> registry)`
- **method** `private Data(int version, @Nonnull ComponentRegistry<ECS_TYPE> registry, DataChange... dataChanges)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `emptySupplierArray()`
- **ctor** `emptySupplierArray()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < this.componentSize; i++)`
- **ctor** `for(int i = 0; i < this.sortedSystems.length; i++)`
- **ctor** `for(i = 0; i < this.componentSize; i++)`
- **ctor** `for(i = 0; i < this.resourceSize; i++)`
- **ctor** `for(i = 0; i < this.systemSize; i++)`
- **ctor** `get()`
- **ctor** `get()`
- **method** `Codec<T> getComponentCodec(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `String getComponentId(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **method** `int getComponentSize()`  
  _public_
- **method** `?> getComponentType(String id)`
- **method** `DataChange getDataChange(int index)`  
  _public_
- **method** `int getDataChangeCount()`  
  _public_
- **method** `BuilderCodec<Holder<ECS_TYPE>> getEntityCodec()`  
  _public_
- **ctor** `getInt(id)`
- **ctor** `getInt(id)`
- **ctor** `getInt(systemTypeClass)`
- **method** `ComponentRegistry<ECS_TYPE> getRegistry()`  
  _public_
- **method** `BuilderCodec<T> getResourceCodec(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `String getResourceId(@Nonnull ResourceType<ECS_TYPE, ?> resourceType)`  
  _public_
- **method** `int getResourceSize()`  
  _public_
- **method** `?> getResourceType(int index)`
- **method** `?> getResourceType(String id)`
- **method** `ISystem<ECS_TYPE> getSystem(int systemIndex)`  
  _public_
- **method** `T getSystem(int systemIndex, SystemType<ECS_TYPE, T> systemType)`
- **method** `BitSet getSystemIndexesForType(@Nonnull SystemType<ECS_TYPE, T> systemType)`
- **method** `int getSystemSize()`  
  _public_
- **method** `T> getSystemType(Class<? super T> systemTypeClass)`
- **method** `ISystem<ECS_TYPE>> getSystemType(int systemTypeIndex)`
- **method** `int getSystemTypeSize()`  
  _public_
- **method** `int getVersion()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.sortedSystems[i] == system)`
- **method** `int indexOf(ISystem<ECS_TYPE> system)`  
  _public_
- **method** `new Object2IntOpenHashMap(registry.componentIdToIndex)`
- **method** `new Object2IntOpenHashMap(registry.resourceIdToIndex)`
- **method** `new Object2IntOpenHashMap(registry.systemTypeClassToIndex)`
- **method** `new Object2ObjectOpenHashMap(this.componentSize)`
- **ctor** `put(this.componentIds[i], this.componentCodecs[i])`
- **ctor** `requireNonNull(this.registry)`
- **ctor** `return(this.version == data.version)`
- **method** `String toString()`  
  _public_
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validateRegistry(this.registry)`
- **ctor** `validateRegistry(this.registry)`

