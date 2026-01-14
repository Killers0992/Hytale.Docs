# builtin/buildertools/commands/PrefabCommand$PrefabDeleteCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/PrefabCommand$PrefabDeleteCommand.java`

## Types

### class `PrefabDeleteCommand`

```java
class PrefabDeleteCommand extends CommandBase /* */
```

#### Fields

- `boolean isOwner`
- `PrefabStore module`
- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `Path relativize`
- `Path resolve`
- `Path serverPrefabsPath`
- `Store<EntityStore> store`

#### Methods / Constructors

- **ctor** `catch(IOException e)`
- **ctor** `delete(resolve)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `getServerPrefabsPath()`
- **ctor** `getStore()`
- **ctor** `if(playerRefComponent != null)`
- **ctor** `isOwner(playerRefComponent)`
- **method** `public PrefabDeleteCommand()`
- **ctor** `relativize(serverPrefabsPath, resolve)`
- **ctor** `requirePermission("hytale.editor.prefab.manage")`
- **ctor** `resolve(name)`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("delete", "server.commands.prefab.delete.desc", true)`

