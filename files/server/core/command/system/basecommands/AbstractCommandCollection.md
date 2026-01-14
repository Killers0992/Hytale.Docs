# server/core/command/system/basecommands/AbstractCommandCollection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/basecommands/AbstractCommandCollection.java`

## Types

### class `AbstractCommandCollection`

```java
abstract class AbstractCommandCollection extends AbstractAsyncCommand /* */
```

#### Fields

- `Message message`

#### Methods / Constructors

- **method** `public AbstractCommandCollection(@Nonnull String name, @Nonnull String description)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _final_
- **method** `Message getFullUsage(@Nonnull CommandSender sender)`  
  _public_
- **method** `return getUsageShort(sender, false)`
- **ctor** `getUsageString(sender)`
- **method** `Message getUsageString(@Nonnull CommandSender sender)`  
  _public_
- **ctor** `sendMessage(message)`
- **ctor** `super(name, description)`

