# component/spatial/SpatialResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/spatial/SpatialResource.java`

## Types

### class `SpatialResource`

```java
public class SpatialResource implements Resource<ECS_TYPE> /* */
```

#### Fields

- `ObjectList<Ref<ECS_TYPE>> list`
- `return list`
- `SpatialData<Ref<ECS_TYPE>> spatialData`  
  _final_
- `SpatialStructure<T> spatialStructure`  
  _final_
- `ThreadLocal<ObjectList<Ref<?>>> THREAD_LOCAL_REFERENCE_LIST`  
  _final_

#### Methods / Constructors

- **ctor** `clear()`
- **method** `Resource<ECS_TYPE> clone()`  
  _public_
- **ctor** `get()`
- **method** `SpatialData<Ref<ECS_TYPE>> getSpatialData()`  
  _public_
- **method** `SpatialStructure<T> getSpatialStructure()`  
  _public_
- **method** `ObjectList<Ref<ECS_TYPE>> getThreadLocalReferenceList()`
- **method** `public SpatialResource(@Nonnull SpatialStructure<T> spatialStructure)`
- **method** `new UnsupportedOperationException("Not supported yet.")`
- **ctor** `withInitial(it.unimi.dsi.fastutil.objects.ObjectArrayList::new)`

