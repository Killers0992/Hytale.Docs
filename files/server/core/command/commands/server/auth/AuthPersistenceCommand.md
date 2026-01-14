# server/core/command/commands/server/auth/AuthPersistenceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthPersistenceCommand.java`

## Types

### class `AuthPersistenceCommand`

```java
public class AuthPersistenceCommand extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `String availableTypes`
- `AuthCredentialStoreProvider> codec`
- `Message MESSAGE_AVAILABLE`  
  _final_
- `Message MESSAGE_CHANGED`  
  _final_
- `Message MESSAGE_CURRENT`  
  _final_
- `Message MESSAGE_SINGLEPLAYER`  
  _final_
- `Message MESSAGE_UNKNOWN_TYPE`  
  _final_
- `AuthCredentialStoreProvider newProvider`
- `AuthCredentialStoreProvider provider`
- `RequiredArg<String> typeArg`  
  _final_
- `String typeName`
- `String typeName`

#### Methods / Constructors

- **method** `public AuthPersistenceCommand()`
- **ctor** `color(Color.RED)`
- **ctor** `color(Color.YELLOW)`
- **ctor** `color(Color.GRAY)`
- **ctor** `color(Color.GREEN)`
- **ctor** `color(Color.RED)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAuthCredentialStoreProvider()`
- **ctor** `getCodecFor(typeName)`
- **ctor** `getDefaultValue()`
- **ctor** `getInstance()`
- **ctor** `if(codec == null)`
- **ctor** `sendMessage(MESSAGE_SINGLEPLAYER)`
- **ctor** `sendMessage(AuthPersistenceCommand.MESSAGE_SINGLEPLAYER)`
- **ctor** `setAuthCredentialStoreProvider(newProvider)`
- **ctor** `SetPersistenceVariant()`
- **ctor** `super("persistence", "server.commands.auth.persistence.desc")`
- **ctor** `super("server.commands.auth.persistence.variant.desc")`
- **ctor** `swapCredentialStoreProvider(newProvider)`

### class `SetPersistenceVariant`

```java
static class SetPersistenceVariant extends CommandBase /* */
```

#### Fields

- `ServerAuthManager authManager`
- `AuthCredentialStoreProvider> codec`
- `AuthCredentialStoreProvider newProvider`
- `RequiredArg<String> typeArg`  
  _final_
- `String typeName`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getCodecFor(typeName)`
- **ctor** `getDefaultValue()`
- **ctor** `getInstance()`
- **ctor** `if(codec == null)`
- **ctor** `sendMessage(AuthPersistenceCommand.MESSAGE_SINGLEPLAYER)`
- **ctor** `setAuthCredentialStoreProvider(newProvider)`
- **ctor** `SetPersistenceVariant()`
- **ctor** `super("server.commands.auth.persistence.variant.desc")`
- **ctor** `swapCredentialStoreProvider(newProvider)`

