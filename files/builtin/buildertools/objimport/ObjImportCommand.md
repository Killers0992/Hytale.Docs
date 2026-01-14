# builtin/buildertools/objimport/ObjImportCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/objimport/ObjImportCommand.java`

## Types

### class `ObjImportCommand`

```java
public class ObjImportCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "obj" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `if(playerComponent == null)`
- **method** `public ObjImportCommand()`
- **ctor** `requirePermission("hytale.editor.selection.clipboard")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("importobj", "server.commands.importobj.desc")`

