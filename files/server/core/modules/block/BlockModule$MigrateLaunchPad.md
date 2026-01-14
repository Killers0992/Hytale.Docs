# server/core/modules/block/BlockModule$MigrateLaunchPad.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/block/BlockModule$MigrateLaunchPad.java`

## Types

### class `MigrateLaunchPad`

```java
public class MigrateLaunchPad extends BlockModule.MigrationSystem /* */
```

#### Fields

- `LaunchPad launchPad`
- `UnknownComponents<ChunkStore> unknown`

#### Methods / Constructors

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponentType()`
- **ctor** `if(launchPad != null)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

