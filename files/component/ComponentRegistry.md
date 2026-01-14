# component/ComponentRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/ComponentRegistry.java`

## Types

### class `ComponentRegistry`

```java
public class ComponentRegistry implements IComponentRegistry<ECS_TYPE>
```

#### Fields

- `QuerySystem<ECS_TYPE> archetypeSystem`
- `QuerySystem<ECS_TYPE> archetypeSystem`
- `QuerySystem<ECS_TYPE> archetypeSystem`
- `ArchetypeTickingSystem<ECS_TYPE>> archetypeTickingSystemType`
- `BitSet bitSet`
- `boolean bypassClassCheck`
- `T> clazz`
- `T> clazz`
- `T> clazz`
- `Codec<Component<ECS_TYPE>>> codecMap`
- `Codec<Component<ECS_TYPE>>> codecMap`
- `Component<ECS_TYPE>>[] componentCodecs`
- `Component<ECS_TYPE>>[] componentCodecs`
- `String[] componentIds`  
  _private_
- `String[] componentIds`  
  _final_
- `Object2IntMap<String> componentIdToIndex`  
  _final_
- `Object2IntMap<String> componentIdToIndex`  
  _final_
- `int componentIndex`
- `BitSet componentIndexReuse`  
  _final_
- `int componentSize`  
  _private_
- `int componentSize`  
  _final_
- `Component<ECS_TYPE>>[] componentSuppliers`
- `Component<ECS_TYPE>>[] componentSuppliers`
- `T> componentType`
- `return componentType`
- `Component<ECS_TYPE>> componentType`
- `return componentType`
- `Component<ECS_TYPE>>[] componentTypes`
- `Component<ECS_TYPE>>[] componentTypes`
- `Data<ECS_TYPE> data`  
  _private_
- `Data<?> data`
- `DataChange[] dataChanges`  
  _final_
- `StampedLock dataLock`  
  _final_
- `ReadWriteLock dataUpdateLock`  
  _final_
- `int DEFAULT_INITIAL_SIZE`  
  _final_
- `BsonDocument document`
- `return document`
- `BuilderCodec<Holder<ECS_TYPE>> entityCodec`  
  _final_
- `EcsEvent>> entityEventTypeClassToIndex`
- `?> eventSystem`
- `?> eventSystem`
- `?> eventType`
- `?> eventType`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `return false`
- `Codec<Component<ECS_TYPE>>> function`
- `int highestUsedIndex`
- `int highestUsedIndex`
- `int highestUsedIndex`
- `int highestUsedIndex`
- `int highestUsedIndex`
- `int highestUsedIndex`
- `Holder<ECS_TYPE> holder`
- `return holder`
- `Holder<ECS_TYPE> holder`
- `return holder`
- `Holder<ECS_TYPE> holder`
- `return holder`
- `Holder<ECS_TYPE> holder`
- `return holder`
- `Holder<ECS_TYPE> holder`
- `ReferenceQueue<Holder<ECS_TYPE>> holderReferenceQueue`  
  _final_
- `Thread holderReferenceThread`  
  _final_
- `Set<Reference<Holder<ECS_TYPE>>> holders`  
  _final_
- `HolderSystem<ECS_TYPE>> holderSystemType`
- `int i`
- `int i`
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
- `int lastIndex`
- `int lastIndex`
- `Store<ECS_TYPE> lastStore`
- `ISystem<ECS_TYPE> lastSystem`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `long lock`
- `HytaleLogger LOGGER`  
  _final_
- `int newLength`
- `int newLength`
- `NonSerialized<ECS_TYPE>> nonSerializedComponentType`
- `NonTicking<ECS_TYPE>> nonTickingComponentType`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList<ComponentChange> objectArrayList`
- `ObjectArrayList<SystemChange> objectArrayList`
- `ObjectArrayList<SystemChange> objectArrayList`
- `Data<ECS_TYPE> oldData`
- `Query<ECS_TYPE> query`
- `Query<ECS_TYPE> query`
- `Query<ECS_TYPE> query`
- `QuerySystem<ECS_TYPE>> querySystemType`
- `ReadWriteArchetypeQuery<ECS_TYPE> readWriteQuery`
- `?>> refChangeSystemType`
- `AtomicInteger REFERENCE_THREAD_COUNTER`  
  _final_
- `RefSystem<ECS_TYPE>> refSystemType`
- `ComponentRegistry<ECS_TYPE> registry`  
  _final_
- `Resource<ECS_TYPE>>[] resourceCodecs`
- `Resource<ECS_TYPE>>[] resourceCodecs`
- `String[] resourceIds`  
  _private_
- `String[] resourceIds`  
  _final_
- `Object2IntMap<String> resourceIdToIndex`  
  _final_
- `Object2IntMap<String> resourceIdToIndex`  
  _final_
- `int resourceIndex`
- `BitSet resourceIndexReuse`  
  _final_
- `int resourceSize`  
  _private_
- `int resourceSize`  
  _final_
- `Resource<ECS_TYPE>>[] resourceSuppliers`
- `Resource<ECS_TYPE>>[] resourceSuppliers`
- `T> resourceType`
- `return resourceType`
- `Resource<ECS_TYPE>> resourceType`
- `return resourceType`
- `Resource<ECS_TYPE>>[] resourceTypes`
- `Resource<ECS_TYPE>>[] resourceTypes`
- `RunWhenPausedSystem<ECS_TYPE>> runWhenPausedSystemType`
- `boolean shutdown`  
  _private_
- `ISystem<ECS_TYPE>[] sortedSystems`  
  _private_
- `ISystem<ECS_TYPE>[] sortedSystems`  
  _final_
- `Store<ECS_TYPE> store`
- `Store<ECS_TYPE> store`
- `return store`
- `int storeIndex`
- `int storeIndex`
- `int storeIndex`
- `StampedLock storeLock`  
  _final_
- `Store<ECS_TYPE>[] stores`  
  _private_
- `int storeSize`  
  _private_
- `ISystem<ECS_TYPE> system`
- `ISystem<ECS_TYPE> system`
- `ISystem<ECS_TYPE>>> systemBypassClassCheck`
- `boolean systemChanged`
- `ISystem> systemClass`
- `ISystem> systemClass`
- `ISystem<ECS_TYPE>>> systemClasses`
- `SystemGroup<ECS_TYPE> systemGroup`
- `return systemGroup`
- `SystemGroup<ECS_TYPE> systemGroup`
- `return systemGroup`
- `int systemGroupIndex`
- `int systemGroupIndex`
- `BitSet systemGroupIndexReuse`  
  _final_
- `SystemGroup<ECS_TYPE>[] systemGroups`  
  _private_
- `int systemGroupSize`  
  _private_
- `int systemIndex`
- `int systemIndex`
- `int systemIndex`
- `int systemIndex`
- `return systemIndex`
- `ISystem<ECS_TYPE>[] systems`  
  _private_
- `int systemSize`  
  _private_
- `int systemSize`  
  _final_
- `T> systemType`
- `return systemType`
- `T> systemType`
- `return systemType`
- `T> systemType`
- `return systemType`
- `T> systemType`
- `return systemType`
- `T> systemType`
- `return systemType`
- `T> systemType`
- `return systemType`
- `ISystem<ECS_TYPE>> systemType`
- `boolean systemTypeChanged`
- `ISystem<ECS_TYPE>>> systemTypeClassToIndex`
- `ISystem<ECS_TYPE>>> systemTypeClassToIndex`
- `int systemTypeClassToIndexInt`
- `int systemTypeIndex`
- `int systemTypeIndex`
- `int systemTypeIndex`
- `int systemTypeIndex`
- `int systemTypeIndex`
- `int systemTypeIndex`
- `int systemTypeIndex`
- `BitSet systemTypeIndexReuse`  
  _final_
- `ISystem<ECS_TYPE>>[] systemTypes`
- `ISystem<ECS_TYPE>>[] systemTypes`
- `int systemTypeSize`  
  _private_
- `int systemTypeSize`  
  _final_
- `BitSet[] systemTypeToSystemIndex`  
  _private_
- `BitSet[] systemTypeToSystemIndex`  
  _final_
- `System<ECS_TYPE> theSystem`
- `System<ECS_TYPE> theSystem`
- `TickableSystem<ECS_TYPE>> tickableSystemType`
- `TickingSystem<ECS_TYPE>> tickingSystemType`
- `return true`
- `int UNASSIGNED_INDEX`  
  _final_
- `UnknownComponents<ECS_TYPE>> unknownComponentType`
- `int unsortedSystemIndex`
- `int unsortedSystemIndex`
- `Optional<Integer> version`
- `int version`  
  _final_
- `KeyedCodec<Integer> VERSION`  
  _final_
- `EcsEvent>> worldEventTypeClassToIndex`

#### Methods / Constructors

- **method** `Data<ECS_TYPE> _internal_getData()`  
  _protected_
- **method** `Holder<ECS_TYPE> _internal_newEntityHolder()`  
  _protected_
- **ctor** `accept(store)`
- **method** `Store<ECS_TYPE> addStore(@Nonnull ECS_TYPE externalData, @Nonnull IResourceStorage resourceStorage)`  
  _public_
- **method** `Store<ECS_TYPE> addStore(@Nonnull ECS_TYPE externalData, @Nonnull IResourceStorage resourceStorage, Consumer<Store<ECS_TYPE>> consumer)`  
  _public_
- **method** `return addStore0(externalData, resourceStorage, _store -> { /* */ /* */ })`
- **method** `return addStore0(externalData, resourceStorage, consumer)`
- **method** `Store<ECS_TYPE> addStore0(@Nonnull ECS_TYPE externalData, @Nonnull IResourceStorage resourceStorage, Consumer<Store<ECS_TYPE>> consumer)`  
  _private_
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
- **ctor** `arraycopy(this.systems, 0, this.sortedSystems, 0, this.systems.length)`
- **ctor** `asDocument()`
- **ctor** `assertInStoreThread()`
- **method** `void assertInStoreThread()`  
  _public_
- **method** `new AssertionError("Data can only be accessed from a store thread!")`
- **method** `new AtomicInteger()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **method** `new BitSet()`
- **ctor** `build()`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `clear(index)`
- **ctor** `clear(this.componentSize, componentIndex)`
- **ctor** `clear(index)`
- **ctor** `clear(this.resourceSize, resourceIndex)`
- **ctor** `clear(systemTypeIndex)`
- **ctor** `clear(this.systemTypeSize, systemTypeIndex)`
- **ctor** `clear()`
- **ctor** `clear(systemTypeIndex)`
- **ctor** `clear(this.systemTypeSize, systemTypeIndex)`
- **ctor** `clear()`
- **ctor** `clear(systemTypeIndex)`
- **ctor** `clear(this.systemTypeSize, systemTypeIndex)`
- **ctor** `clear()`
- **ctor** `clear(systemGroupIndex)`
- **ctor** `clear(this.systemGroupSize, systemGroupIndex)`
- **method** `public ComponentRegistry()`
- **ctor** `containsKey(systemClass)`
- **ctor** `copyOf(this.componentIds, newLength)`
- **ctor** `copyOf(this.componentCodecs, newLength)`
- **ctor** `copyOf(this.componentSuppliers, newLength)`
- **ctor** `copyOf(this.componentTypes, newLength)`
- **ctor** `copyOf(this.resourceIds, newLength)`
- **ctor** `copyOf(this.resourceCodecs, newLength)`
- **ctor** `copyOf(this.resourceSuppliers, newLength)`
- **ctor** `copyOf(this.resourceTypes, newLength)`
- **ctor** `copyOf(this.systems, this.systems.length)`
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
- **method** `T createComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `T createResource(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `private Data(@Nonnull ComponentRegistry<ECS_TYPE> registry)`
- **method** `private Data(int version, @Nonnull ComponentRegistry<ECS_TYPE> registry, DataChange... dataChanges)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **method** `Holder<ECS_TYPE> deserialize(@Nonnull BsonDocument entityDocument)`  
  _public_
- **method** `Holder<ECS_TYPE> deserialize(@Nonnull BsonDocument entityDocument, int version)`  
  _public_
- **ctor** `doDataUpdate()`
- **method** `Data<ECS_TYPE> doDataUpdate()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `emptySupplierArray()`
- **ctor** `emptySupplierArray()`
- **method** `new EntityEventType(this, EntityEventSystem.class, clazz, systemTypeIndex)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `new ExtraInfo(version)`
- **ctor** `for(int i = 0; i < 16; i++)`
- **ctor** `for(int storeIndex = this.storeSize - 1; storeIndex >= 0; storeIndex--)`
- **ctor** `for(int unsortedSystemIndex = this.systemSize - 1; unsortedSystemIndex >= 0; unsortedSystemIndex--)`
- **ctor** `for(int i = 0; i < this.storeSize; i++)`
- **ctor** `for(DataChange dataChange : dataChanges)`
- **ctor** `for(int systemTypeIndex = 0; systemTypeIndex < this.systemTypeSize; systemTypeIndex++)`
- **ctor** `for(int systemIndex = 0; systemIndex < this.systemSize; systemIndex++)`
- **ctor** `for(int i = 0; i < this.storeSize; i++)`
- **ctor** `for(Reference<Holder<ECS_TYPE>> holderReference : this.holders)`
- **ctor** `for(int i = 0; i < this.componentSize; i++)`
- **ctor** `for(int i = 0; i < this.sortedSystems.length; i++)`
- **ctor** `for(i = 0; i < this.componentSize; i++)`
- **ctor** `for(i = 0; i < this.resourceSize; i++)`
- **ctor** `for(i = 0; i < this.systemSize; i++)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(entityDocument)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **method** `ArchetypeTickingSystem<ECS_TYPE>> getArchetypeTickingSystemType()`
- **ctor** `getBoolean(systemClass)`
- **ctor** `getClass()`
- **ctor** `getClass()`
- **method** `Codec<T> getComponentCodec(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `String getComponentId(@Nonnull ComponentType<ECS_TYPE, ?> componentType)`  
  _public_
- **method** `int getComponentSize()`  
  _public_
- **method** `?> getComponentType(String id)`
- **method** `Data<ECS_TYPE> getData()`  
  _public_
- **method** `DataChange getDataChange(int index)`  
  _public_
- **method** `int getDataChangeCount()`  
  _public_
- **method** `ReadWriteLock getDataUpdateLock()`  
  _public_
- **method** `BuilderCodec<Holder<ECS_TYPE>> getEntityCodec()`  
  _public_
- **ctor** `getEntityCodec()`
- **method** `BuilderCodec<Holder<ECS_TYPE>> getEntityCodec()`  
  _public_
- **method** `T> getEntityEventTypeForClass(Class<T> eClass)`
- **method** `HolderSystem<ECS_TYPE>> getHolderSystemType()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getIndex()`
- **ctor** `getInt(systemClass)`
- **ctor** `getInt(eClass)`
- **ctor** `getInt(eClass)`
- **ctor** `getInt(id)`
- **ctor** `getInt(id)`
- **ctor** `getInt(systemTypeClass)`
- **method** `NonSerialized<ECS_TYPE>> getNonSerializedComponentType()`
- **method** `NonTicking<ECS_TYPE>> getNonTickingComponentType()`
- **ctor** `getQuery()`
- **ctor** `getQuery()`
- **ctor** `getQuery()`
- **method** `QuerySystem<ECS_TYPE>> getQuerySystemType()`
- **method** `?>> getRefChangeSystemType()`
- **method** `RefSystem<ECS_TYPE>> getRefSystemType()`
- **method** `ComponentRegistry<ECS_TYPE> getRegistry()`  
  _public_
- **method** `BuilderCodec<T> getResourceCodec(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `String getResourceId(@Nonnull ResourceType<ECS_TYPE, ?> resourceType)`  
  _public_
- **method** `int getResourceSize()`  
  _public_
- **method** `?> getResourceType(int index)`
- **method** `?> getResourceType(String id)`
- **method** `RunWhenPausedSystem<ECS_TYPE>> getRunWhenPausedSystemType()`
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
- **method** `TickableSystem<ECS_TYPE>> getTickableSystemType()`
- **method** `TickingSystem<ECS_TYPE>> getTickingSystemType()`
- **method** `UnknownComponents<ECS_TYPE>> getUnknownComponentType()`
- **method** `int getVersion()`  
  _public_
- **method** `T> getWorldEventTypeForClass(Class<T> eClass)`
- **ctor** `grow(index)`
- **ctor** `grow(index)`
- **method** `int hashCode()`  
  _public_
- **method** `boolean hasSystem(@Nonnull ISystem<ECS_TYPE> system)`  
  _public_
- **method** `boolean hasSystemClass(@Nonnull Class<T> systemClass)`
- **method** `boolean hasSystemGroup(@Nonnull SystemGroup<ECS_TYPE> group)`  
  _public_
- **method** `boolean hasSystemType(@Nonnull SystemType<ECS_TYPE, T> systemType)`
- **ctor** `if(codec != null && !skipValidation)`
- **ctor** `if(system instanceof QuerySystem)`
- **ctor** `if(codec != null)`
- **ctor** `if(system instanceof QuerySystem)`
- **ctor** `if(query instanceof ReadWriteArchetypeQuery)`
- **ctor** `if(!bypassClassCheck)`
- **ctor** `if(system instanceof System)`
- **ctor** `if(system instanceof EntityEventSystem)`
- **ctor** `if(system instanceof WorldEventSystem)`
- **ctor** `if(system == null)`
- **ctor** `if(system instanceof QuerySystem)`
- **ctor** `if(system instanceof System)`
- **ctor** `if(this.componentIds.length <= index)`
- **ctor** `if(componentIndex == this.componentSize - 1)`
- **ctor** `if(this.resourceIds.length <= index)`
- **ctor** `if(resourceIndex == this.resourceSize - 1)`
- **ctor** `if(this.systemTypes.length <= systemTypeIndex)`
- **ctor** `if(systemTypeIndex == this.systemTypeSize - 1)`
- **ctor** `if(this.systemTypes.length <= systemTypeIndex)`
- **ctor** `if(systemTypeIndex == this.systemTypeSize - 1)`
- **ctor** `if(this.systemTypes.length <= systemTypeIndex)`
- **ctor** `if(systemTypeIndex == this.systemTypeSize - 1)`
- **ctor** `if(this.systemGroups.length <= systemGroupIndex)`
- **ctor** `if(systemGroupIndex == this.systemGroupSize - 1)`
- **ctor** `if(this.systems.length <= systemIndex)`
- **ctor** `if(systemIndex != lastIndex)`
- **ctor** `if(this.stores.length <= storeIndex)`
- **ctor** `if(storeIndex != lastIndex)`
- **ctor** `if(dataChange instanceof SystemChange)`
- **ctor** `if(dataChange instanceof SystemTypeChange)`
- **ctor** `if(systemChanged)`
- **ctor** `if(this.sortedSystems.length < this.systems.length)`
- **ctor** `if(systemChanged || systemTypeChanged)`
- **ctor** `if(systemType != null)`
- **ctor** `if(this.sortedSystems[i] == system)`
- **method** `new IllegalArgumentException("UnknownComponentType can not be unregistered!")`
- **method** `new IllegalArgumentException("System is already registered!")`
- **method** `new IllegalArgumentException("System is not registered!")`
- **method** `new IllegalArgumentException("id '" + id + "' already exists!")`
- **method** `new IllegalArgumentException("id '" + id + "' already exists!")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Registry has been shutdown")`
- **method** `new IllegalStateException("Store is already shutdown!")`
- **method** `int indexOf(ISystem<ECS_TYPE> system)`  
  _public_
- **ctor** `init(this, tClass, index)`
- **ctor** `init(this, tClass, index)`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **method** `boolean isShutdown()`  
  _public_
- **ctor** `lock()`
- **ctor** `logOrThrowValidatorExceptions(LOGGER, "Default Asset Validation Failed!\n")`
- **ctor** `logOrThrowValidatorExceptions(LOGGER, "Default Asset Validation Failed!\n")`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `Holder<ECS_TYPE> newHolder()`  
  _public_
- **method** `Holder<ECS_TYPE> newHolder(@Nonnull Archetype<ECS_TYPE> archetype, @Nonnull Component<ECS_TYPE>[] components)`  
  _public_
- **ctor** `newKeySet()`
- **ctor** `nextSetBit(0)`
- **ctor** `nextSetBit(0)`
- **ctor** `nextSetBit(0)`
- **ctor** `nextSetBit(0)`
- **ctor** `nextSetBit(0)`
- **ctor** `nextSetBit(0)`
- **method** `new Object2BooleanOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(16)`
- **method** `new Object2IntOpenHashMap(registry.componentIdToIndex)`
- **method** `new Object2IntOpenHashMap(registry.resourceIdToIndex)`
- **method** `new Object2IntOpenHashMap(registry.systemTypeClassToIndex)`
- **method** `new Object2ObjectOpenHashMap(this.componentSize)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `onAdd(this.data)`
- **ctor** `onSpinWait()`
- **ctor** `onSystemRegistered()`
- **ctor** `onSystemUnregistered()`
- **ctor** `previousClearBit(componentIndex - 1)`
- **ctor** `previousClearBit(resourceIndex - 1)`
- **ctor** `previousClearBit(systemTypeIndex - 1)`
- **ctor** `previousClearBit(systemTypeIndex - 1)`
- **ctor** `previousClearBit(systemTypeIndex - 1)`
- **ctor** `previousClearBit(systemGroupIndex - 1)`
- **ctor** `put(systemClass, true)`
- **ctor** `put(id, index)`
- **ctor** `put(id, index)`
- **ctor** `put(clazz, systemTypeIndex)`
- **ctor** `put(clazz, systemTypeIndex)`
- **ctor** `put(clazz, systemTypeIndex)`
- **ctor** `put(this.componentIds[i], this.componentCodecs[i])`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **method** `new ReentrantReadWriteLock()`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull Supplier<T> supplier)`
- **method** `return registerComponent(tClass, null, null, supplier, false)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec)`
- **method** `return registerComponent(tClass, id, codec, codec::getDefaultValue, false)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec, boolean skipValidation)`
- **method** `return registerComponent(tClass, id, codec, codec::getDefaultValue, skipValidation)`
- **method** `T> registerComponent(@Nonnull Class<? super T> tClass, @Nullable String id, @Nullable BuilderCodec<T> codec, @Nonnull Supplier<T> supplier, boolean skipValidation)`
- **ctor** `registerComponent0(componentRegistration)`
- **method** `T> registerComponent0(@Nonnull ComponentRegistration<ECS_TYPE, T> registration)`
- **method** `T> registerComponent0(@Nonnull Class<? super T> tClass, @Nullable String id, @Nullable BuilderCodec<T> codec, @Nonnull Supplier<T> supplier, @Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `T> registerEntityEventType(@Nonnull Class<? super T> eventTypeClass)`
- **ctor** `registerEntityEventType0(eventTypeClass)`
- **method** `T> registerEntityEventType0(@Nonnull Class<? super T> eventTypeClass)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nonnull Supplier<T> supplier)`
- **method** `return registerResource(tClass, null, null, supplier)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nonnull String id, @Nonnull BuilderCodec<T> codec)`
- **method** `return registerResource(tClass, id, codec, codec::getDefaultValue)`
- **method** `T> registerResource(@Nonnull Class<? super T> tClass, @Nullable String id, @Nullable BuilderCodec<T> codec, @Nonnull Supplier<T> supplier)`
- **ctor** `registerResource0(resourceRegistration)`
- **method** `T> registerResource0(@Nonnull ResourceRegistration<ECS_TYPE, T> registration)`
- **method** `T> registerResource0(@Nonnull Class<? super T> tClass, @Nullable String id, @Nullable BuilderCodec<T> codec, @Nonnull Supplier<T> supplier, @Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `ECS_TYPE>> registerSpatialResource(@Nonnull Supplier<SpatialStructure<Ref<ECS_TYPE>>> supplier)`
- **method** `void registerSystem(@Nonnull ISystem<ECS_TYPE> system)`  
  _public_
- **ctor** `registerSystem(system, false)`
- **method** `void registerSystem(@Nonnull ISystem<ECS_TYPE> system, boolean bypassClassCheck)`  
  _public_
- **ctor** `registerSystem0(system)`
- **method** `void registerSystem0(@Nonnull ISystem<ECS_TYPE> system)`  
  _private_
- **method** `SystemGroup<ECS_TYPE> registerSystemGroup()`  
  _public_
- **method** `SystemGroup<ECS_TYPE> registerSystemGroup(Set<Dependency<ECS_TYPE>> dependencies)`  
  _public_
- **ctor** `registerSystemGroup0(dependencies)`
- **method** `SystemGroup<ECS_TYPE> registerSystemGroup0(@Nonnull Set<Dependency<ECS_TYPE>> dependencies)`  
  _private_
- **method** `T> registerSystemType(@Nonnull Class<? super T> systemTypeClass)`
- **ctor** `registerSystemType0(systemTypeClass)`
- **method** `T> registerSystemType0(@Nonnull Class<? super T> systemTypeClass)`
- **method** `T> registerWorldEventType(@Nonnull Class<? super T> eventTypeClass)`
- **ctor** `registerWorldEventType0(eventTypeClass)`
- **method** `T> registerWorldEventType0(@Nonnull Class<? super T> eventTypeClass)`
- **ctor** `removeInt(this.componentIds[componentIndex])`
- **ctor** `removeInt(this.resourceIds[resourceIndex])`
- **method** `void removeStore(@Nonnull Store<ECS_TYPE> store)`  
  _public_
- **ctor** `removeStore0(store)`
- **method** `void removeStore0(@Nonnull Store<ECS_TYPE> store)`  
  _private_
- **ctor** `requireNonNull(codec)`
- **ctor** `requireNonNull(codec)`
- **ctor** `requireNonNull(codec)`
- **ctor** `requireNonNull(this.registry)`
- **ctor** `return(this.version == data.version)`
- **method** `BsonDocument serialize(@Nonnull Holder<ECS_TYPE> holder)`  
  _public_
- **ctor** `set(componentIndex)`
- **ctor** `set(resourceIndex)`
- **ctor** `set(systemTypeIndex)`
- **ctor** `set(systemTypeIndex)`
- **ctor** `set(systemTypeIndex)`
- **ctor** `set(systemGroupIndex)`
- **ctor** `set(systemIndex)`
- **ctor** `setDaemon(true)`
- **method** `void shutdown()`  
  _public_
- **ctor** `shutdown0()`
- **method** `void shutdown0()`
- **ctor** `shutdown0(this.data)`
- **ctor** `shutdown0(this.data)`
- **method** `new StampedLock()`
- **method** `new StampedLock()`
- **ctor** `start()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryConvertToReadLock(lock)`
- **ctor** `tryWriteLock()`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock(lock)`
- **ctor** `unlock()`
- **ctor** `unlockRead(lock)`
- **ctor** `unlockRead(lock)`
- **ctor** `unlockRead(lock)`
- **ctor** `unlockWrite(lock)`
- **ctor** `unlockWrite(lock)`
- **ctor** `unlockWrite(lock)`
- **method** `void unregisterComponent(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **ctor** `unregisterComponent0(componentType)`
- **method** `void unregisterComponent0(@Nonnull ComponentType<ECS_TYPE, T> componentType)`
- **method** `void unregisterEntityEventType(@Nonnull EntityEventType<ECS_TYPE, T> eventType)`
- **ctor** `unregisterEntityEventType0(eventType)`
- **method** `void unregisterEntityEventType0(@Nonnull EntityEventType<ECS_TYPE, T> eventType)`
- **method** `void unregisterResource(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **ctor** `unregisterResource0(resourceType)`
- **method** `void unregisterResource0(@Nonnull ResourceType<ECS_TYPE, T> resourceType)`
- **method** `void unregisterSystem(@Nonnull Class<? extends ISystem<ECS_TYPE>> systemClass)`  
  _public_
- **ctor** `unregisterSystem0(unsortedSystemIndex, system)`
- **ctor** `unregisterSystem0(unsortedSystemIndex, system)`
- **method** `void unregisterSystem0(int systemIndex, @Nonnull ISystem<ECS_TYPE> system)`  
  _private_
- **method** `void unregisterSystemGroup(@Nonnull SystemGroup<ECS_TYPE> systemGroup)`  
  _public_
- **ctor** `unregisterSystemGroup0(systemGroup)`
- **method** `void unregisterSystemGroup0(@Nonnull SystemGroup<ECS_TYPE> systemType)`  
  _private_
- **method** `void unregisterSystemType(@Nonnull SystemType<ECS_TYPE, T> systemType)`
- **ctor** `unregisterSystemType0(systemType)`
- **method** `void unregisterSystemType0(@Nonnull SystemType<ECS_TYPE, T> systemType)`
- **method** `void unregisterWorldEventType(@Nonnull WorldEventType<ECS_TYPE, T> eventType)`
- **ctor** `unregisterWorldEventType0(eventType)`
- **method** `void unregisterWorldEventType0(@Nonnull WorldEventType<ECS_TYPE, T> eventType)`
- **ctor** `updateData(oldData, this.data)`
- **ctor** `updateData(oldData, this.data)`
- **method** `void updateData0(@Nonnull DataChange... dataChanges)`  
  _private_
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate(this)`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validate()`
- **ctor** `validateRegistry(this)`
- **ctor** `validateRegistry(this)`
- **ctor** `validateRegistry(this)`
- **ctor** `validateRegistry(this)`
- **ctor** `validateRegistry(this.registry)`
- **ctor** `validateRegistry(this.registry)`
- **method** `new WorldEventType(this, WorldEventSystem.class, clazz, systemTypeIndex)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

### class `Data`

```java
static class Data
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

