# server/spawning/beacons/InitialBeaconDelay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/InitialBeaconDelay.java`

## Types

### class `InitialBeaconDelay`

```java
public class InitialBeaconDelay implements Component<EntityStore> /* */
```

#### Fields

- `InitialBeaconDelay delay`
- `return delay`
- `double loadTimeSpawnDelay`  
  _private_
- `return true`

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `InitialBeaconDelay> getComponentType()`
- **ctor** `getInitialBeaconDelayComponentType()`
- **method** `new InitialBeaconDelay()`
- **ctor** `randomRange(initialSpawnDelay[0], initialSpawnDelay[1])`
- **method** `void setLoadTimeSpawnDelay(double loadTimeSpawnDelay)`  
  _public_
- **ctor** `setLoadTimeSpawnDelay(this.loadTimeSpawnDelay)`
- **method** `void setupInitialSpawnDelay(@Nonnull double[] initialSpawnDelay)`  
  _public_
- **method** `boolean tickLoadTimeSpawnDelay(float dt)`  
  _public_

