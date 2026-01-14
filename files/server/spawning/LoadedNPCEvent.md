# server/spawning/LoadedNPCEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/LoadedNPCEvent.java`

## Types

### class `LoadedNPCEvent`

```java
public class LoadedNPCEvent implements IEvent<Void> /* */
```

#### Fields

- `BuilderInfo builderInfo`  
  _private_

#### Methods / Constructors

- **method** `BuilderInfo getBuilderInfo()`  
  _public_
- **method** `new IllegalArgumentException("BuilderInfo builder must be spawnable for event")`
- **method** `public LoadedNPCEvent(@Nonnull BuilderInfo builderInfo)`
- **ctor** `requireNonNull(builderInfo, "builderInfo can't be null for event")`
- **method** `String toString()`  
  _public_

