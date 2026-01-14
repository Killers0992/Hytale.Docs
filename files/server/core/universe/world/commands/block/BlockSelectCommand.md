# server/core/universe/world/commands/block/BlockSelectCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/block/BlockSelectCommand.java`

## Types

### class `BlockSelectCommand`

```java
public class BlockSelectCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `FlagArg allFlag`  
  _final_
- `SingleArgumentType<BlockFlipType> BLOCK_FLIP_TYPE`  
  _final_
- `OptionalArg<BlockFlipType> flipTypeArg`  
  _final_
- `OptionalArg<String> groundArg`  
  _final_
- `Message MESSAGE_COMMANDS_BLOCK_SELECT_DONE`  
  _final_
- `Message MESSAGE_COMMANDS_BLOCK_SELECT_NO_SELECTION_PROVIDER`  
  _final_
- `DefaultArg<Integer> paddingArg`  
  _final_
- `OptionalArg<String> regexArg`  
  _final_
- `OptionalArg<String> sortArg`  
  _final_
- `SingleArgumentType<VariantRotation> VARIANT_ROTATION`  
  _final_
- `OptionalArg<VariantRotation> variantRotationArg`  
  _final_

#### Methods / Constructors

- **method** `public BlockSelectCommand()`
- **method** `new EnumArgumentType("server.commands.parsing.argtype.blockfliptype.name", BlockFlipType.class)`
- **method** `new EnumArgumentType("server.commands.parsing.argtype.variantrotation.name", VariantRotation.class)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `super("blockselect", "server.commands.block.select.desc")`
- **ctor** `translation("server.commands.block.select.done")`
- **ctor** `translation("server.commands.block.select.noSelectionProvider")`
- **ctor** `withFlagArg("all", "server.commands.block.select.all.desc")`

