# builtin/buildertools/commands/CopyCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/CopyCommand.java`

## Types

### class `CopyCommand`

```java
public class CopyCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `BuilderToolsPlugin.BuilderState builderState`
- `int copySettings`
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
- `Vector3i max`
- `Message MESSAGE_BUILDER_TOOLS_COPY_CUT_NO_SELECTION`  
  _final_
- `Vector3i min`
- `Vector3i min`
- `boolean noEntities`
- `boolean noEntities`
- `FlagArg noEntitiesFlag`  
  _final_
- `FlagArg noEntitiesFlag`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `BlockSelection selection`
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
- **ctor** `catch(PrefabCopyException e)`
- **method** `public CopyCommand()`
- **ctor** `copyOrCut(r, xMin, yMin, zMin, xMax, yMax, zMax, copySettings, componentAccessor)`
- **method** `public CopyRegionCommand()`
- **method** `void copySelection(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void copySelection(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull BuilderToolsPlugin.BuilderState builderState, int settings)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getSelection()`
- **ctor** `getSelection()`
- **ctor** `getSelectionMax()`
- **ctor** `getSelectionMax()`
- **ctor** `getSelectionMin()`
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
- **ctor** `sendMessage(MESSAGE_BUILDER_TOOLS_COPY_CUT_NO_SELECTION)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("copy", "server.commands.copy.desc")`
- **ctor** `super("server.commands.copy.desc")`
- **ctor** `translation("server.builderTools.copycut.noSelection")`
- **ctor** `withFlagArg("noEntities", "server.commands.copy.noEntities.desc")`
- **ctor** `withFlagArg("onlyEntities", "server.commands.copy.entitiesonly.desc")`
- **ctor** `withFlagArg("empty", "server.commands.copy.empty.desc")`
- **ctor** `withFlagArg("keepanchors", "server.commands.copy.keepanchors.desc")`
- **ctor** `withFlagArg("noEntities", "server.commands.copy.noEntities.desc")`
- **ctor** `withFlagArg("onlyEntities", "server.commands.copy.entitiesonly.desc")`
- **ctor** `withFlagArg("empty", "server.commands.copy.empty.desc")`
- **ctor** `withFlagArg("keepanchors", "server.commands.copy.keepanchors.desc")`

### class `CopyRegionCommand`

```java
static class CopyRegionCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `int copySettings`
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
- **ctor** `copyOrCut(r, xMin, yMin, zMin, xMax, yMax, zMax, copySettings, componentAccessor)`
- **method** `public CopyRegionCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `super("server.commands.copy.desc")`
- **ctor** `withFlagArg("noEntities", "server.commands.copy.noEntities.desc")`
- **ctor** `withFlagArg("onlyEntities", "server.commands.copy.entitiesonly.desc")`
- **ctor** `withFlagArg("empty", "server.commands.copy.empty.desc")`
- **ctor** `withFlagArg("keepanchors", "server.commands.copy.keepanchors.desc")`

