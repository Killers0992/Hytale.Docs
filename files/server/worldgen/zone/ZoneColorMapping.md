# server/worldgen/zone/ZoneColorMapping.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zone/ZoneColorMapping.java`

## Types

### class `ZoneColorMapping`

```java
public class ZoneColorMapping
```

#### Fields

- `Int2ObjectMap<Zone[]> mapping`  
  _final_

#### Methods / Constructors

- **method** `void add(int rgb, Zone zone)`  
  _public_
- **ctor** `add(rgb, new Zone[] { zone })`
- **method** `void add(int rgb, Zone[] zones)`  
  _public_
- **method** `Zone[] get(int rgb)`  
  _public_
- **ctor** `get(rgb)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `put(rgb, zones)`
- **method** `String toString()`  
  _public_

