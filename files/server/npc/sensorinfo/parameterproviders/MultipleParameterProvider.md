# server/npc/sensorinfo/parameterproviders/MultipleParameterProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/sensorinfo/parameterproviders/MultipleParameterProvider.java`

## Types

### class `MultipleParameterProvider`

```java
public class MultipleParameterProvider implements ParameterProvider /* */
```

#### Fields

- `Int2ObjectMap<ParameterProvider> providers`  
  _final_

#### Methods / Constructors

- **method** `void addParameterProvider(int parameter, ParameterProvider provider)`  
  _public_
- **method** `void clear()`  
  _public_
- **ctor** `forEach(ParameterProvider::clear)`
- **ctor** `get(parameter)`
- **method** `ParameterProvider getParameterProvider(int parameter)`  
  _public_
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `put(parameter, provider)`

