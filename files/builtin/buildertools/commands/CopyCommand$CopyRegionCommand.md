# builtin/buildertools/commands/CopyCommand$CopyRegionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/CopyCommand$CopyRegionCommand.java`

## Types

### class `CopyRegionCommand`

```java
class CopyRegionCommand extends AbstractPlayerCommand /* */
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

