# server/core/command/commands/utility/lighting/LightingGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/lighting/LightingGetCommand.java`

## Types

### class `LightingGetCommand`

```java
public class LightingGetCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `byte blueLight`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `ChunkStore chunkStore`
- `boolean displayHex`
- `Message errorMessage`
- `byte greenLight`
- `FlagArg hexFlag`  
  _final_
- `String hexString`
- `short lightValue`
- `Message messageToSend`
- `Vector3i position`
- `RequiredArg<RelativeIntPosition> positionArg`  
  _final_
- `byte redLight`
- `BlockSection section`
- `byte skyLight`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getLightRaw(x, y, z)`
- **ctor** `getLightValue(lightValue, 0)`
- **ctor** `getLightValue(lightValue, 1)`
- **ctor** `getLightValue(lightValue, 2)`
- **ctor** `getLightValue(lightValue, 3)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `if(displayHex)`
- **ctor** `indexChunkFromBlock(x, z)`
- **method** `public LightingGetCommand()`
- **ctor** `sendMessage(errorMessage)`
- **ctor** `sendMessage(messageToSend)`
- **ctor** `super("get", "server.commands.light.get.desc")`
- **ctor** `toHexString(lightValue)`
- **ctor** `withFlagArg("hex", "server.commands.light.get.hex.desc")`
- **ctor** `withRequiredArg("x y z", "server.commands.light.get.position.desc", ArgTypes.RELATIVE_BLOCK_POSITION)`

