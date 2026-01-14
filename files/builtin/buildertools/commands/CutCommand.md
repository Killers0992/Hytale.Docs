# builtin/buildertools/commands/CutCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/CutCommand.java`

## Types

### class `CutCommand`

```java
public class CutCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `BuilderToolsPlugin.BuilderState builderState`
- `int cutSettings`
- `FlagArg emptyFlag`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `boolean entitiesOnly`
- `boolean entitiesOnly`
- `FlagArg entitiesOnlyFlag`  
  _final_
- `FlagArg entitiesOnlyFlag`  
  _final_
- `FlagArg keepAnchorsFlag`  
  _final_
- `FlagArg keepAnchorsFlag`  
  _final_
- `Vector3i max`
- `Message MESSAGE_BUILDER_TOOLS_COPY_CUT_NO_SELECTION`  
  _final_
- `Vector3i min`
- `boolean noEntities`
- `boolean noEntities`
- `FlagArg noEntitiesFlag`  
  _final_
- `FlagArg noEntitiesFlag`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `BlockSelection selection`
- `int settings`
- `int settings`
- `int settingsFinal`
- `int xMax`
- `RequiredArg<Integer> xMaxArg`  
  _final_
- `int xMin`
- `RequiredArg<Integer> xMinArg`  
  _final_
- `int yMax`
- `RequiredArg<Integer> yMaxArg`  
  _final_
- `int yMin`
- `RequiredArg<Integer> yMinArg`  
  _final_
- `int zMax`
- `RequiredArg<Integer> zMaxArg`  
  _final_
- `int zMin`
- `RequiredArg<Integer> zMinArg`  
  _final_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `catch(PrefabCopyException e)`
- **ctor** `catch(PrefabCopyException e)`
- **ctor** `copyOrCut(r, xMin, yMin, zMin, xMax, yMax, zMax, cutSettings, componentAccessor)`
- **method** `public CutCommand()`
- **method** `public CutRegionCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getSelection()`
- **ctor** `getSelectionMax()`
- **ctor** `getSelectionMin()`
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `requirePermission("hytale.editor.selection.clipboard")`
- **ctor** `sendMessage(MESSAGE_BUILDER_TOOLS_COPY_CUT_NO_SELECTION)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("cut", "server.commands.cut.desc")`
- **ctor** `super("server.commands.cut.desc")`
- **ctor** `translation("server.builderTools.copycut.noSelection")`
- **ctor** `withFlagArg("noEntities", "server.commands.cut.noEntities.desc")`
- **ctor** `withFlagArg("onlyEntities", "server.commands.cut.entitiesonly.desc")`
- **ctor** `withFlagArg("empty", "server.commands.cut.empty.desc")`
- **ctor** `withFlagArg("keepanchors", "server.commands.cut.keepanchors.desc")`
- **ctor** `withFlagArg("noEntities", "server.commands.cut.noEntities.desc")`
- **ctor** `withFlagArg("onlyEntities", "server.commands.cut.entitiesonly.desc")`
- **ctor** `withFlagArg("empty", "server.commands.cut.empty.desc")`
- **ctor** `withFlagArg("keepanchors", "server.commands.cut.keepanchors.desc")`

### class `CutRegionCommand`

```java
static class CutRegionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `int cutSettings`
- `FlagArg emptyFlag`  
  _final_
- `boolean entitiesOnly`
- `FlagArg entitiesOnlyFlag`  
  _final_
- `FlagArg keepAnchorsFlag`  
  _final_
- `boolean noEntities`
- `FlagArg noEntitiesFlag`  
  _final_
- `Player playerComponent`
- `int settings`
- `int xMax`
- `RequiredArg<Integer> xMaxArg`  
  _final_
- `int xMin`
- `RequiredArg<Integer> xMinArg`  
  _final_
- `int yMax`
- `RequiredArg<Integer> yMaxArg`  
  _final_
- `int yMin`
- `RequiredArg<Integer> yMinArg`  
  _final_
- `int zMax`
- `RequiredArg<Integer> zMaxArg`  
  _final_
- `int zMin`
- `RequiredArg<Integer> zMinArg`  
  _final_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `catch(PrefabCopyException e)`
- **ctor** `copyOrCut(r, xMin, yMin, zMin, xMax, yMax, zMax, cutSettings, componentAccessor)`
- **method** `public CutRegionCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `super("server.commands.cut.desc")`
- **ctor** `withFlagArg("noEntities", "server.commands.cut.noEntities.desc")`
- **ctor** `withFlagArg("onlyEntities", "server.commands.cut.entitiesonly.desc")`
- **ctor** `withFlagArg("empty", "server.commands.cut.empty.desc")`
- **ctor** `withFlagArg("keepanchors", "server.commands.cut.keepanchors.desc")`

