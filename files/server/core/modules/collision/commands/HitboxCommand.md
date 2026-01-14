# server/core/modules/collision/commands/HitboxCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/commands/HitboxCommand.java`

## Types

### class `HitboxCommand`

```java
public class HitboxCommand extends AbstractCommandCollection /* */
```

#### Fields

- `int blockDepth`
- `int blockHeight`
- `BlockType> blockTypeAssetMap`
- `int blockWidth`
- `BlockBoundingBoxes boundingBox`
- `Box boundingBox`
- `BlockBoundingBoxes> boundingBoxAssetMap`
- `double depth`
- `Set<Message> detailMessages`
- `Box[] details`
- `Message header`
- `double height`
- `RequiredArg<String> hitboxArg`  
  _final_
- `String name`
- `int numberOfBlocks`
- `int numberOfFillerBlocks`
- `BlockBoundingBoxes.RotatedVariantBoxes rotated`
- `double threshold`
- `OptionalArg<Double> thresholdArg`  
  _final_
- `int totalNumberOfFillerBlocks`
- `double width`

#### Methods / Constructors

- **ctor** `depth()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `Message formatBox(@Nonnull Box box)`  
  _static_
- **ctor** `get(context)`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `getAsset(name)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBoundingBox()`
- **ctor** `getDetailBoxes()`
- **ctor** `height()`
- **method** `public HitboxCommand()`
- **method** `public HitboxExtentsCommand()`
- **method** `public HitboxGetCommand()`
- **ctor** `if(boundingBox != null)`
- **ctor** `if(details.length > 0)`
- **ctor** `param("maxZ", box.max.z)`
- **ctor** `super("hitbox", "server.commands.hitbox.desc")`
- **ctor** `super("server.commands.hitbox.desc")`
- **ctor** `super("extents", "server.commands.hitbox.extents.desc")`
- **ctor** `translation("server.commands.hitbox.details.header")`
- **ctor** `width()`

### class `HitboxGetCommand`

```java
static class HitboxGetCommand extends CommandBase /* */
```

#### Fields

- `BlockBoundingBoxes boundingBox`
- `Set<Message> detailMessages`
- `Box[] details`
- `Message header`
- `RequiredArg<String> hitboxArg`  
  _final_
- `String name`
- `BlockBoundingBoxes.RotatedVariantBoxes rotated`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `getAsset(name)`
- **ctor** `getDetailBoxes()`
- **method** `public HitboxGetCommand()`
- **ctor** `if(boundingBox != null)`
- **ctor** `if(details.length > 0)`
- **ctor** `super("server.commands.hitbox.desc")`
- **ctor** `translation("server.commands.hitbox.details.header")`

### class `HitboxExtentsCommand`

```java
static class HitboxExtentsCommand extends CommandBase /* */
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

