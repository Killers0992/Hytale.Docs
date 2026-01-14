# server/core/modules/singleplayer/commands/PlayCommandBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/singleplayer/commands/PlayCommandBase.java`

## Types

### class `PlayCommandBase`

```java
abstract class PlayCommandBase extends CommandBase /* */
```

#### Fields

- `Access access`
- `Access commandAccess`  
  _final_
- `boolean enabled`
- `OptionalArg<Boolean> enabledArg`  
  _final_
- `SingleplayerModule singleplayerModule`  
  _final_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getAccess()`
- **ctor** `if(!Constants.SINGLEPLAYER)`
- **ctor** `if(!enabled && access == this.commandAccess)`
- **method** `else if(enabled && access != this.commandAccess)`
- **ctor** `if(access == this.commandAccess)`
- **method** `protected PlayCommandBase(@Nonnull String name, @Nonnull String description, @Nonnull SingleplayerModule singleplayerModule, @Nonnull Access commandAccess)`
- **ctor** `requestServerAccess(Access.Private)`
- **ctor** `requestServerAccess(this.commandAccess)`
- **ctor** `requestServerAccess(Access.Private)`
- **ctor** `requestServerAccess(this.commandAccess)`
- **ctor** `super(name, description)`

