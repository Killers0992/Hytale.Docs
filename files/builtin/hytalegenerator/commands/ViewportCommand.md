# builtin/hytalegenerator/commands/ViewportCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/commands/ViewportCommand.java`

## Types

### class `ViewportCommand`

```java
public class ViewportCommand extends AbstractPlayerCommand
```

#### Fields

- `Runnable activeTask`  
  _private_
- `AssetManager assetManager`  
  _final_
- `BuilderToolsPlugin.BuilderState builderState`
- `FlagArg deleteFlag`  
  _final_
- `Vector3i max_voxelGrid`
- `Vector3i min_voxelGrid`
- `Player playerComponent`
- `Vector3d playerPosition_voxelGrid`
- `Integer radius`
- `OptionalArg<Integer> radiusArg`  
  _final_
- `BlockSelection selection`
- `NViewport viewport`
- `Bounds3i viewportBounds_voxelGrid`

#### Methods / Constructors

- **ctor** `add(Vector3i.ALL_ONES)`
- **method** `new Bounds3i(min_voxelGrid, max_voxelGrid)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `getSelection()`
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `if(this.activeTask != null)`
- **ctor** `if(radius != null)`
- **ctor** `registerReloadListener(this.activeTask)`
- **ctor** `run()`
- **ctor** `super("Viewport", "Establishes a worldgen viewport on the selected region.")`
- **ctor** `toVector3i()`
- **ctor** `unregisterReloadListener(this.activeTask)`
- **method** `public ViewportCommand(@Nonnull AssetManager assetManager)`
- **ctor** `withFlagArg("delete", "Deletes the existing Viewport instance.")`

