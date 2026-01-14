# server/core/command/commands/utility/lighting/LightingInfoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/lighting/LightingInfoCommand.java`

## Types

### class `LightingInfoCommand`

```java
public class LightingInfoCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `ChunkLightingManager chunkLighting`
- `Store<ChunkStore> chunkStoreStore`
- `FlagArg detailFlag`  
  _final_
- `AtomicInteger globalLightCount`
- `int hasGlobalCount`
- `int hasLocalCount`
- `AtomicInteger localLightCount`
- `BlockSection section`
- `AtomicInteger total`
- `int y`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int y = 0; y < 10; y++)`
- **ctor** `getAndAdd(10)`
- **ctor** `getAndAdd(hasLocalCount)`
- **ctor** `getAndAdd(hasGlobalCount)`
- **ctor** `getChunkLighting()`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getStore()`
- **method** `public LightingInfoCommand()`
- **ctor** `super("info", "server.commands.lighting.info.desc")`
- **ctor** `withFlagArg("detail", "server.commands.lighting.info.detail.desc")`

