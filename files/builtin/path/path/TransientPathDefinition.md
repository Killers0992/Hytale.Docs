# builtin/path/path/TransientPathDefinition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/path/TransientPathDefinition.java`

## Types

### class `TransientPathDefinition`

```java
public class TransientPathDefinition
```

#### Fields

- `ArrayDeque<RelativeWaypointDefinition> queue`
- `double scale`  
  _final_
- `List<RelativeWaypointDefinition> waypointDefinitions`  
  _final_

#### Methods / Constructors

- **method** `IPath<SimplePathWaypoint> buildPath(@Nonnull Vector3d position, @Nonnull Vector3f rotation)`  
  _public_
- **ctor** `buildPath(position, rotation, queue, this.scale)`
- **method** `public TransientPathDefinition(List<RelativeWaypointDefinition> waypointDefinitions, double scale)`

