# server/npc/AllNPCsLoadedEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/AllNPCsLoadedEvent.java`

## Types

### class `AllNPCsLoadedEvent`

```java
public class AllNPCsLoadedEvent implements IEvent<Void> /* */
```

#### Fields

- `Int2ObjectMap<BuilderInfo> allNPCs`  
  _final_
- `Int2ObjectMap<BuilderInfo> loadedNPCs`  
  _final_

#### Methods / Constructors

- **method** `public AllNPCsLoadedEvent(@Nonnull Int2ObjectMap<BuilderInfo> allNPCs, @Nonnull Int2ObjectMap<BuilderInfo> loadedNPCs)`
- **method** `Int2ObjectMap<BuilderInfo> getAllNPCs()`  
  _public_
- **method** `Int2ObjectMap<BuilderInfo> getLoadedNPCs()`  
  _public_
- **ctor** `requireNonNull(allNPCs, "Map of all NPCs must not be empty in AllNPCsLoadedEvent")`
- **ctor** `requireNonNull(loadedNPCs, "Map of loaded NPCs must not be empty in AllNPCsLoadedEvent")`
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiable(allNPCs)`
- **ctor** `unmodifiable(loadedNPCs)`

