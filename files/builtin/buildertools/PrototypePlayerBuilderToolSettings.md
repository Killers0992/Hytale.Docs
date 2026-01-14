# builtin/buildertools/PrototypePlayerBuilderToolSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/PrototypePlayerBuilderToolSettings.java`

## Types

### class `PrototypePlayerBuilderToolSettings`

```java
public class PrototypePlayerBuilderToolSettings
```

### class `FluidChange`

```java
final class FluidChange extends Record
```

#### Fields

- `Vector3i blockChangeOffsetOrigin`  
  _private_
- `return false`
- `return false`
- `int fluidId`  
  _final_
- `byte fluidLevel`  
  _final_
- `Vector3i lastBrushPosition`  
  _private_
- `LongOpenHashSet longs`
- `return longs`
- `long packedBlockLocation`
- `PrototypePlayerBuilderToolSettings prototypeSettings`
- `return true`
- `return true`
- `UUIDComponent uuidComponent`
- `int x`  
  _final_
- `int y`  
  _final_
- `int z`  
  _final_

#### Methods / Constructors

- **ctor** `add(longs)`
- **method** `LongOpenHashSet addIgnoredPaintOperation()`  
  _public_
- **method** `new BrushConfigCommandExecutor(this.brushConfig)`
- **ctor** `clearHistoryUntilFitMaxLength()`
- **method** `void clearHistoryUntilFitMaxLength()`  
  _public_
- **ctor** `clearHistoryUntilFitMaxLength()`
- **method** `void clearLastBrushPosition()`  
  _public_
- **method** `boolean containsLocation(int x, int y, int z)`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `public FluidChange(int x, int y, int z, int fluidId, byte fluidLevel)`
- **method** `int fluidId()`  
  _public_
- **method** `byte fluidLevel()`  
  _public_
- **ctor** `for(LongOpenHashSet locations : this.ignoredPaintOperations)`
- **method** `Vector3i getBlockChangeOffsetOrigin()`  
  _public_
- **method** `BlockChange[] getBlockChangesForPlaySelectionToolPasteMode()`  
  _public_
- **method** `BrushConfig getBrushConfig()`  
  _public_
- **method** `BrushConfigCommandExecutor getBrushConfigCommandExecutor()`  
  _public_
- **method** `String getCurrentlyLoadedBrushConfigName()`  
  _public_
- **method** `FluidChange[] getFluidChangesForPlaySelectionToolPasteMode()`  
  _public_
- **method** `LinkedList<LongOpenHashSet> getIgnoredPaintOperations()`  
  _public_
- **method** `Vector3i getLastBrushPosition()`  
  _public_
- **method** `int getMaxLengthOfIgnoredPaintOperations()`  
  _public_
- **method** `UUID getPlayer()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **ctor** `if(!this.isInSelectionTransformationMode)`
- **method** `boolean isInSelectionTransformationMode()`  
  _public_
- **method** `boolean isLoadingBrush()`  
  _public_
- **method** `boolean isOkayToDoCommandsOnSelection(Ref<EntityStore> ref, @Nonnull Player player, ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean isShouldShowEditorSettings()`  
  _public_
- **method** `new LongOpenHashSet()`
- **ctor** `pack(x, y, z)`
- **method** `public PrototypePlayerBuilderToolSettings(UUID player)`
- **ctor** `removeFirst()`
- **ctor** `sendMessage(MESSAGE_BUILDER_TOOLS_CANNOT_PERFORM_COMMAND_IN_TRANSFORMATION_MODE)`
- **method** `void setBlockChangeOffsetOrigin(@Nullable Vector3i blockChangeOffsetOrigin)`  
  _public_
- **method** `void setBlockChangesForPlaySelectionToolPasteMode(@Nullable BlockChange[] blockChangesForPlaySelectionToolPasteMode)`  
  _public_
- **method** `void setBrushConfig(BrushConfig brushConfig)`  
  _public_
- **method** `void setCurrentlyLoadedBrushConfigName(String currentlyLoadedBrushConfigName)`  
  _public_
- **method** `void setFluidChangesForPlaySelectionToolPasteMode(@Nullable FluidChange[] fluidChanges)`  
  _public_
- **method** `void setInSelectionTransformationMode(boolean inSelectionTransformationMode)`  
  _public_
- **method** `void setLastBrushPosition(@Nullable Vector3i lastBrushPosition)`  
  _public_
- **method** `void setLoadingBrush(boolean loadingBrush)`  
  _public_
- **method** `void setMaxLengthOfIgnoredPaintOperations(int maxLengthOfIgnoredPaintOperations)`  
  _public_
- **method** `void setShouldShowEditorSettings(boolean shouldShowEditorSettings)`  
  _public_
- **method** `void setUsePrototypeBrushConfigurations(boolean usePrototypeBrushConfigurations)`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `boolean usePrototypeBrushConfigurations()`  
  _public_
- **method** `int x()`  
  _public_
- **method** `int y()`  
  _public_
- **method** `int z()`  
  _public_

