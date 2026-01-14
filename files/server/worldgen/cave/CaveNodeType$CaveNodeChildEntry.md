# server/worldgen/cave/CaveNodeType$CaveNodeChildEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/CaveNodeType$CaveNodeChildEntry.java`

## Types

### class `CaveNodeChildEntry`

```java
public class CaveNodeChildEntry
```

#### Fields

- `Vector3d anchor`  
  _final_
- `double chance`  
  _final_
- `IDoubleRange childrenLimit`  
  _final_
- `CaveNodeChildEntry[] EMPTY_ARRAY`  
  _final_
- `Vector3d offset`  
  _final_
- `OrientationModifier pitchModifier`  
  _final_
- `IDoubleRange repeat`  
  _final_
- `PrefabRotation[] rotation`  
  _final_
- `IWeightedMap<CaveNodeType> types`  
  _final_
- `CaveYawMode yawMode`  
  _final_
- `OrientationModifier yawModifier`  
  _final_

#### Methods / Constructors

- **method** `float calc(float param2Float, Random param2Random)`
- **method** `public CaveNodeChildEntry(@Nonnull IWeightedMap<CaveNodeType> types, @Nonnull Vector3d anchor, @Nonnull Vector3d offset, @Nonnull PrefabRotation[] rotation, @Nullable IDoubleRange childrenLimit, @Nonnull IDoubleRange repeat, @Nonnull OrientationModifier pitchModifier, @Nonnull OrientationModifier yawModifier, double chance, @Nonnull CaveYawMode yawMode)`
- **method** `Vector3d getAnchor()`  
  _public_
- **method** `double getChance()`  
  _public_
- **method** `IDoubleRange getChildrenLimit()`  
  _public_
- **method** `Vector3d getOffset()`  
  _public_
- **method** `OrientationModifier getPitchModifier()`  
  _public_
- **method** `IDoubleRange getRepeat()`  
  _public_
- **method** `PrefabRotation getRotation(@Nonnull Random random)`  
  _public_
- **method** `IWeightedMap<CaveNodeType> getTypes()`  
  _public_
- **method** `CaveYawMode getYawMode()`  
  _public_
- **method** `OrientationModifier getYawModifier()`  
  _public_

### interface `OrientationModifier`

```java
static interface OrientationModifier
```

#### Methods / Constructors

- **method** `float calc(float param2Float, Random param2Random)`

