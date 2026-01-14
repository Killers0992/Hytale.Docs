# server/npc/sensorinfo/WrappedInfoProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/sensorinfo/WrappedInfoProvider.java`

## Types

### class `WrappedInfoProvider`

```java
public class WrappedInfoProvider implements InfoProvider /* */
```

#### Fields

- `int i`
- `InfoProvider info`
- `return null`
- `return null`
- `ExtraInfoProvider passedExtraInfo`  
  _protected_
- `IPositionProvider positionMatch`  
  _private_
- `List<Sensor> sensors`  
  _final_
- `E specificInfo`
- `return specificInfo`

#### Methods / Constructors

- **ctor** `add(sensor)`
- **method** `void addMatch(Sensor sensor)`  
  _public_
- **ctor** `clear()`
- **method** `void clearMatches()`  
  _public_
- **method** `void clearPositionMatch()`  
  _public_
- **ctor** `for(int i = 0; i < this.sensors.size()`
- **method** `E getExtraInfo(Class<E> clazz)`
- **ctor** `getExtraInfo(clazz)`
- **method** `ParameterProvider getParameterProvider(int parameter)`  
  _public_
- **method** `E getPassedExtraInfo(Class<E> clazz)`
- **method** `IPositionProvider getPositionProvider()`  
  _public_
- **ctor** `getSensorInfo()`
- **method** `boolean hasPosition()`  
  _public_
- **ctor** `if(info != null)`
- **method** `new ObjectArrayList()`
- **method** `void passExtraInfo(E provider)`
- **method** `void setPositionMatch(IPositionProvider provider)`  
  _public_
- **method** `public WrappedInfoProvider()`
- **method** `public WrappedInfoProvider(Sensor[] sensors)`

