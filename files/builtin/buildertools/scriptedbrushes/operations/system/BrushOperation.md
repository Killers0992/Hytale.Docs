# builtin/buildertools/scriptedbrushes/operations/system/BrushOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/system/BrushOperation.java`

## Types

### class `BrushOperation`

```java
abstract class BrushOperation
```

#### Fields

- `Supplier<BrushOperation>> BRUSH_OPERATION_REGISTRY`
- `BrushOperationSetting<T> brushOperationSetting`
- `return brushOperationSetting`
- `BrushOperationSetting<T> brushOperationSetting`
- `return brushOperationSetting`
- `String description`  
  _final_
- `String name`  
  _final_
- `CodecMapCodec<BrushOperation> OPERATION_CODEC`  
  _final_
- `BrushOperationSetting<?>> registeredOperationSettings`

#### Methods / Constructors

- **method** `public BrushOperation(String name, String description)`
- **method** `new CodecMapCodec("Id")`
- **method** `BrushOperationSetting<T> createBrushSetting(@Nonnull String name, String description, T defaultValue, ArgumentType<T> argumentType)`
- **method** `BrushOperationSetting<T> createBrushSetting(@Nonnull String name, String description, T defaultValue, ArgumentType<T> argumentType, Function<BrushOperationSetting<T>, String> toStringFunction)`
- **method** `String getDescription()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `BrushOperationSetting<?>> getRegisteredOperationSettings()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> paramRef, @Nonnull BrushConfig paramBrushConfig, @Nonnull BrushConfigCommandExecutor paramBrushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **method** `void preExecutionModifyBrushConfig(BrushConfigCommandExecutor brushConfigCommandExecutor, int operationIndex)`  
  _public_
- **ctor** `put("dimensions", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.dimensions.DimensionsOperation::new)`
- **ctor** `put("randomdimensions", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.dimensions.RandomizeDimensionsOperation::new)`
- **ctor** `put("runcommand", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.RunCommandOperation::new)`
- **ctor** `put("historymask", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.masks.HistoryMaskOperation::new)`
- **ctor** `put("mask", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.masks.MaskOperation::new)`
- **ctor** `put("clearoperationmask", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.ClearOperationMaskOperation::new)`
- **ctor** `put("usebrushmask", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.masks.UseBrushMaskOperation::new)`
- **ctor** `put("useoperationmask", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.masks.UseOperationMaskOperation::new)`
- **ctor** `put("appendmask", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.masks.AppendMaskOperation::new)`
- **ctor** `put("appendmaskfromtoolarg", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.masks.AppendMaskFromToolArgOperation::new)`
- **ctor** `put("ignorebrushsettings", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.global.IgnoreExistingBrushDataOperation::new)`
- **ctor** `put("debug", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.global.DebugBrushOperation::new)`
- **ctor** `put("loop", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.loops.LoopOperation::new)`
- **ctor** `put("loadloop", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.loops.LoadLoopFromToolArgOperation::new)`
- **ctor** `put("looprandom", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.loops.LoopRandomOperation::new)`
- **ctor** `put("loopcircle", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.loops.CircleOffsetAndLoopOperation::new)`
- **ctor** `put("loopcirclefromarg", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.loops.CircleOffsetFromArgOperation::new)`
- **ctor** `put("savebrushconfig", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.saveandload.SaveBrushConfigOperation::new)`
- **ctor** `put("loadbrushconfig", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.saveandload.LoadBrushConfigOperation::new)`
- **ctor** `put("saveindex", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.saveandload.SaveIndexOperation::new)`
- **ctor** `put("loadoperationsfromasset", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.saveandload.LoadOperationsFromAssetOperation::new)`
- **ctor** `put("jump", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpToIndexOperation::new)`
- **ctor** `put("exit", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.ExitOperation::new)`
- **ctor** `put("jumprandom", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpToRandomIndex::new)`
- **ctor** `put("jumpifequal", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpIfStringMatchOperation::new)`
- **ctor** `put("jumpifclicktype", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpIfClickType::new)`
- **ctor** `put("jumpifcompare", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpIfCompareOperation::new)`
- **ctor** `put("jumpifblocktype", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpIfBlockTypeOperation::new)`
- **ctor** `put("jumpiftoolarg", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.flowcontrol.JumpIfToolArgOperation::new)`
- **ctor** `put("pattern", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.BlockPatternOperation::new)`
- **ctor** `put("loadmaterial", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.LoadMaterialFromToolArgOperation::new)`
- **ctor** `put("loadint", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.LoadIntFromToolArgOperation::new)`
- **ctor** `put("lift", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.LiftOperation::new)`
- **ctor** `put("density", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.SetDensity::new)`
- **ctor** `put("set", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.SetOperation::new)`
- **ctor** `put("smooth", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.SmoothOperation::new)`
- **ctor** `put("shape", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.ShapeOperation::new)`
- **ctor** `put("offset", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.offsets.OffsetOperation::new)`
- **ctor** `put("layer", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.LayerOperation::new)`
- **ctor** `put("heightmaplayer", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.HeightmapLayerOperation::new)`
- **ctor** `put("melt", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.MeltOperation::new)`
- **ctor** `put("material", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.MaterialOperation::new)`
- **ctor** `put("delete", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.DeleteOperation::new)`
- **ctor** `put("disableonhold", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.global.DisableHoldInteractionOperation::new)`
- **ctor** `put("randomoffset", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.offsets.RandomOffsetOperation::new)`
- **ctor** `put("erode", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.ErodeOperation::new)`
- **ctor** `put("persistentdata", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.saveandload.PersistentDataOperation::new)`
- **ctor** `put("pasteprefab", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.PastePrefabOperation::new)`
- **ctor** `put("echo", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.EchoOperation::new)`
- **ctor** `put("echoonce", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.EchoOnceOperation::new)`
- **ctor** `put("replace", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.ReplaceOperation::new)`
- **ctor** `put("breakpoint", com.hypixel.hytale.builtin.buildertools.scriptedbrushes.operations.sequential.BreakpointOperation::new)`
- **method** `void resetInternalState()`  
  _public_

