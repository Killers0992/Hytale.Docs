# server/core/command/commands/server/auth/AuthPersistenceCommand$SetPersistenceVariant.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/auth/AuthPersistenceCommand$SetPersistenceVariant.java`

## Types

### class `SetPersistenceVariant`

```java
class SetPersistenceVariant extends CommandBase /* */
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

