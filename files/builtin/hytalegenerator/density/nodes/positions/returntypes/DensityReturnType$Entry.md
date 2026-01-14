# builtin/hytalegenerator/density/nodes/positions/returntypes/DensityReturnType$Entry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/positions/returntypes/DensityReturnType$Entry.java`

## Types

### class `Entry`

```java
class Entry
```

#### Fields

- `LinkedList<Vector3d> keyHistory`  
  _final_
- `Object2DoubleMap<Vector3d> map`  
  _final_
- `Vector3d oldKey`
- `int size`  
  _final_

#### Methods / Constructors

- **ctor** `addFirst(k)`
- **method** `boolean containsKey(Vector3d k)`  
  _public_
- **ctor** `containsKey(k)`
- **method** `public Entry(int size)`
- **method** `double get(Vector3d k)`  
  _public_
- **ctor** `getOrDefault(k, 0.0D)`
- **method** `new IllegalArgumentException("negative size")`
- **method** `void put(Vector3d k, double v)`  
  _public_
- **ctor** `put(k, v)`
- **ctor** `removeDouble(oldKey)`
- **ctor** `removeLast()`

