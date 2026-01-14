# server/core/modules/collision/commands/HitboxCommand$HitboxGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/commands/HitboxCommand$HitboxGetCommand.java`

## Types

### class `HitboxGetCommand`

```java
class HitboxGetCommand extends CommandBase /* */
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

