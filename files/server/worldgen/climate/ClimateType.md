# server/worldgen/climate/ClimateType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/ClimateType.java`

## Types

### class `ClimateType`

```java
public class ClimateType
```

#### Fields

- `ClimateType[] children`  
  _final_
- `ClimateColor color`  
  _final_
- `ClimateType[] EMPTY_ARRAY`  
  _final_
- `int flags`
- `int IS_ISLAND`  
  _final_
- `int IS_ISLAND_SHALLOW_OCEAN`  
  _final_
- `int IS_ISLAND_SHORE`  
  _final_
- `int IS_MAINLAND`  
  _final_
- `int IS_MAINLAND_SHALLOW_OCEAN`  
  _final_
- `int IS_MAINLAND_SHORE`  
  _final_
- `int IS_OCEAN`  
  _final_
- `int IS_SHORE`  
  _final_
- `ClimateColor island`  
  _final_
- `int MASK`  
  _final_
- `int MAX_DEPTH`  
  _final_
- `String name`  
  _final_
- `ClimatePoint[] points`  
  _final_
- `ClimateType type`

#### Methods / Constructors

- **ctor** `accept(type)`
- **method** `public ClimateType(@Nonnull String name, @Nonnull ClimateColor color, @Nonnull ClimateColor island, @Nonnull ClimatePoint[] points, @Nonnull ClimateType[] children)`
- **method** `int color(int id, @Nonnull ClimateGraph climate)`  
  _static_
- **ctor** `for(ClimateType type : types)`
- **ctor** `getType(id & 0x1FFFFFFF)`
- **ctor** `if(depth >= 10)`
- **method** `String name(@Nullable ClimateType parent, @Nonnull ClimateType type)`  
  _static_
- **ctor** `switch(flags)`
- **method** `String toString()`  
  _public_
- **method** `void walk(ClimateType type, Consumer<ClimateType> visitor)`  
  _static_
- **method** `void walk(ClimateType[] types, Consumer<ClimateType> visitor)`  
  _static_
- **ctor** `walkRecursive(type, visitor, 0)`
- **ctor** `walkRecursive(type, visitor, 0)`
- **method** `void walkRecursive(ClimateType type, Consumer<ClimateType> visitor, int depth)`  
  _static_
- **ctor** `walkRecursive(child, visitor, depth + 1)`

