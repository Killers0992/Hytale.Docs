# server/core/modules/collision/commands/HitboxCommand$HitboxExtentsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/commands/HitboxCommand$HitboxExtentsCommand.java`

## Types

### class `HitboxExtentsCommand`

```java
class HitboxExtentsCommand extends CommandBase /* */
```

#### Fields

- `int blockDepth`
- `int blockHeight`
- `BlockType> blockTypeAssetMap`
- `int blockWidth`
- `Box boundingBox`
- `BlockBoundingBoxes> boundingBoxAssetMap`
- `double depth`
- `double height`
- `int numberOfBlocks`
- `int numberOfFillerBlocks`
- `double threshold`
- `OptionalArg<Double> thresholdArg`  
  _final_
- `int totalNumberOfFillerBlocks`
- `double width`

#### Methods / Constructors

- **ctor** `depth()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBoundingBox()`
- **ctor** `height()`
- **method** `public HitboxExtentsCommand()`
- **ctor** `super("extents", "server.commands.hitbox.extents.desc")`
- **ctor** `width()`

