# builtin/hytalegenerator/assets/AssetManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/AssetManager.java`

## Types

### class `AssetManager`

```java
public class AssetManager
```

#### Fields

- `SettingsAsset asset`
- `AssignmentsAsset> assigmentAssets`
- `BiomeAsset> biomeAssets`
- `BlockMaskAsset> blockMaskAssets`
- `DensityAsset> densityAssets`
- `HytaleLogger logger`  
  _final_
- `String msg`
- `List<Runnable> reloadListeners`  
  _private_
- `SettingsAsset settingsAsset`  
  _private_
- `WorldStructureAsset> worldStructureAssets`

#### Methods / Constructors

- **ctor** `add(l)`
- **method** `public AssetManager(@Nonnull EventRegistry eventRegistry, @Nonnull HytaleLogger logger)`
- **ctor** `catch(Exception e)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(Runnable l : this.reloadListeners)`
- **ctor** `get("Settings")`
- **ctor** `get(id)`
- **method** `SettingsAsset getSettingsAsset()`  
  _public_
- **method** `WorldStructureAsset getWorldStructureAsset(@Nonnull String id)`  
  _public_
- **method** `void loadAssignmentsAssets(@Nonnull LoadedAssetsEvent<String, AssignmentsAsset, DefaultAssetMap<String, AssignmentsAsset>> event)`  
  _private_
- **method** `void loadBiomeAssets(@Nonnull LoadedAssetsEvent<String, BiomeAsset, DefaultAssetMap<String, BiomeAsset>> event)`  
  _private_
- **method** `void loadBlockMaskAssets(@Nonnull LoadedAssetsEvent<String, BlockMaskAsset, DefaultAssetMap<String, BlockMaskAsset>> event)`  
  _private_
- **method** `void loadDensityAssets(@Nonnull LoadedAssetsEvent<String, DensityAsset, DefaultAssetMap<String, DensityAsset>> event)`  
  _private_
- **method** `void loadSettingsAssets(@Nonnull LoadedAssetsEvent<String, SettingsAsset, DefaultAssetMap<String, SettingsAsset>> event)`  
  _private_
- **method** `void loadWorldStructureAssets(@Nonnull LoadedAssetsEvent<String, WorldStructureAsset, DefaultAssetMap<String, WorldStructureAsset>> event)`  
  _private_
- **ctor** `log("Loaded Settings asset.")`
- **ctor** `register("SimplexNoise2D", SimplexNoise2dDensityAsset.class, SimplexNoise2dDensityAsset.CODEC)`
- **ctor** `register("SimplexNoise3D", SimplexNoise3DDensityAsset.class, SimplexNoise3DDensityAsset.CODEC)`
- **ctor** `register("Offset", OffsetDensityAsset.class, OffsetDensityAsset.CODEC)`
- **ctor** `register("Sum", SumDensityAsset.class, SumDensityAsset.CODEC)`
- **ctor** `register("Sqrt", SqrtDensityAsset.class, SqrtDensityAsset.CODEC)`
- **ctor** `register("Pow", PowDensityAsset.class, PowDensityAsset.CODEC)`
- **ctor** `register("Multiplier", MultiplierDensityAsset.class, MultiplierDensityAsset.CODEC)`
- **ctor** `register("Amplitude", AmplitudeDensityAsset.class, AmplitudeDensityAsset.CODEC)`
- **ctor** `register("Clamp", ClampDensityAsset.class, ClampDensityAsset.CODEC)`
- **ctor** `register("SmoothClamp", SmoothClampDensityAsset.class, SmoothClampDensityAsset.CODEC)`
- **ctor** `register("Max", MaxDensityAsset.class, MaxDensityAsset.CODEC)`
- **ctor** `register("Min", MinDensityAsset.class, MinDensityAsset.CODEC)`
- **ctor** `register("Floor", FloorDensityAsset.class, FloorDensityAsset.CODEC)`
- **ctor** `register("Ceiling", CeilingDensityAsset.class, CeilingDensityAsset.CODEC)`
- **ctor** `register("SmoothMax", SmoothMaxDensityAsset.class, SmoothMaxDensityAsset.CODEC)`
- **ctor** `register("SmoothMin", SmoothMinDensityAsset.class, SmoothMinDensityAsset.CODEC)`
- **ctor** `register("SmoothFloor", SmoothFloorDensityAsset.class, SmoothFloorDensityAsset.CODEC)`
- **ctor** `register("SmoothCeiling", SmoothCeilingDensityAsset.class, SmoothCeilingDensityAsset.CODEC)`
- **ctor** `register("Constant", ConstantDensityAsset.class, ConstantDensityAsset.CODEC)`
- **ctor** `register("Abs", AbsDensityAsset.class, AbsDensityAsset.CODEC)`
- **ctor** `register("Inverter", InverterDensityAsset.class, InverterDensityAsset.CODEC)`
- **ctor** `register("AmplitudeConstant", AmplitudeConstantAsset.class, AmplitudeConstantAsset.CODEC)`
- **ctor** `register("OffsetConstant", OffsetConstantAsset.class, OffsetConstantAsset.CODEC)`
- **ctor** `register("Pipeline", PipelineDensityAsset.class, PipelineDensityAsset.CODEC)`
- **ctor** `register("Normalizer", NormalizerDensityAsset.class, NormalizerDensityAsset.CODEC)`
- **ctor** `register("Imported", ImportedDensityAsset.class, ImportedDensityAsset.CODEC)`
- **ctor** `register("PositionsCellNoise", PositionsCellNoiseDensityAsset.class, PositionsCellNoiseDensityAsset.CODEC)`
- **ctor** `register("Positions3D", Positions3DDensityAsset.class, Positions3DDensityAsset.CODEC)`
- **ctor** `register("CellNoise2D", CellNoise2DDensityAsset.class, CellNoise2DDensityAsset.CODEC)`
- **ctor** `register("CellNoise3D", CellNoise3DDensityAsset.class, CellNoise3DDensityAsset.CODEC)`
- **ctor** `register("Gradient", GradientDensityAsset.class, GradientDensityAsset.CODEC)`
- **ctor** `register("Scale", ScaleDensityAsset.class, ScaleDensityAsset.CODEC)`
- **ctor** `register("Slider", SliderDensityAsset.class, SliderDensityAsset.CODEC)`
- **ctor** `register("GradientWarp", GradientWarpDensityAsset.class, GradientWarpDensityAsset.CODEC)`
- **ctor** `register("VectorWarp", VectorWarpDensityAsset.class, VectorWarpDensityAsset.CODEC)`
- **ctor** `register("Cache2D", Cache2dDensityAsset_Deprecated.class, Cache2dDensityAsset_Deprecated.CODEC)`
- **ctor** `register("Rotator", RotatorDensityAsset.class, RotatorDensityAsset.CODEC)`
- **ctor** `register("PositionsPinch", PositionsPinchDensityAsset.class, PositionsPinchDensityAsset.CODEC)`
- **ctor** `register("PositionsTwist", PositionsTwistDensityAsset.class, PositionsTwistDensityAsset.CODEC)`
- **ctor** `register("BaseHeight", BaseHeightDensityAsset.class, BaseHeightDensityAsset.CODEC)`
- **ctor** `register("CurveMapper", CurveMapperDensityAsset.class, CurveMapperDensityAsset.CODEC)`
- **ctor** `register("Anchor", AnchorDensityAsset.class, AnchorDensityAsset.CODEC)`
- **ctor** `register("Distance", DistanceDensityAsset.class, DistanceDensityAsset.CODEC)`
- **ctor** `register("Shell", ShellDensityAsset.class, ShellDensityAsset.CODEC)`
- **ctor** `register("Axis", AxisDensityAsset.class, AxisDensityAsset.CODEC)`
- **ctor** `register("Plane", PlaneDensityAsset.class, PlaneDensityAsset.CODEC)`
- **ctor** `register("Switch", SwitchDensityAsset.class, SwitchDensityAsset.CODEC)`
- **ctor** `register("SwitchState", SwitchStateDensityAsset.class, SwitchStateDensityAsset.CODEC)`
- **ctor** `register("Ellipsoid", EllipsoidDensityAsset.class, EllipsoidDensityAsset.CODEC)`
- **ctor** `register("Cube", CubeDensityAsset.class, CubeDensityAsset.CODEC)`
- **ctor** `register("Cuboid", CuboidDensityAsset.class, CuboidDensityAsset.CODEC)`
- **ctor** `register("Cylinder", CylinderDensityAsset.class, CylinderDensityAsset.CODEC)`
- **ctor** `register("CellWallDistance", CellWallDistanceDensityAsset.class, CellWallDistanceDensityAsset.CODEC)`
- **ctor** `register("FastGradientWarp", FastGradientWarpDensityAsset.class, FastGradientWarpDensityAsset.CODEC)`
- **ctor** `register("Mix", MixDensityAsset.class, MixDensityAsset.CODEC)`
- **ctor** `register("MultiMix", MultiMixDensityAsset.class, MultiMixDensityAsset.CODEC)`
- **ctor** `register("XValue", XValueDensityAsset.class, XValueDensityAsset.CODEC)`
- **ctor** `register("YValue", YValueDensityAsset.class, YValueDensityAsset.CODEC)`
- **ctor** `register("ZValue", ZValueDensityAsset.class, ZValueDensityAsset.CODEC)`
- **ctor** `register("XOverride", XOverrideDensityAsset.class, XOverrideDensityAsset.CODEC)`
- **ctor** `register("YOverride", YOverrideDensityAsset.class, YOverrideDensityAsset.CODEC)`
- **ctor** `register("ZOverride", ZOverrideDensityAsset.class, ZOverrideDensityAsset.CODEC)`
- **ctor** `register("Cache", CacheDensityAsset.class, CacheDensityAsset.CODEC)`
- **ctor** `register("Angle", AngleDensityAsset.class, AngleDensityAsset.CODEC)`
- **ctor** `register("Exported", ExportedDensityAsset.class, ExportedDensityAsset.CODEC)`
- **ctor** `register("Terrain", TerrainDensityAsset.class, TerrainDensityAsset.CODEC)`
- **ctor** `register("DistanceToBiomeEdge", DistanceToBiomeEdgeDensityAsset.class, DistanceToBiomeEdgeDensityAsset.CODEC)`
- **ctor** `register("BaseHeight", BaseHeightContentFieldAsset.class, BaseHeightContentFieldAsset.CODEC)`
- **ctor** `register("DAOTerrain", DensityTerrainAsset.class, DensityTerrainAsset.CODEC)`
- **ctor** `register("Simplex", SimplexNoiseAsset.class, SimplexNoiseAsset.CODEC)`
- **ctor** `register("Cell", CellNoiseAsset.class, CellNoiseAsset.CODEC)`
- **ctor** `register("NoiseRange", BasicWorldStructureAsset.class, BasicWorldStructureAsset.CODEC)`
- **ctor** `register("Constant", ConstantMaterialProviderAsset.class, ConstantMaterialProviderAsset.CODEC)`
- **ctor** `register("Solidity", SolidityMaterialProviderAsset.class, SolidityMaterialProviderAsset.CODEC)`
- **ctor** `register("DownwardDepth", DownwardDepthMaterialProviderAsset.class, DownwardDepthMaterialProviderAsset.CODEC)`
- **ctor** `register("DownwardSpace", DownwardSpaceMaterialProviderAsset.class, DownwardSpaceMaterialProviderAsset.CODEC)`
- **ctor** `register("UpwardDepth", UpwardDepthMaterialProviderAsset.class, UpwardDepthMaterialProviderAsset.CODEC)`
- **ctor** `register("UpwardSpace", UpwardSpaceMaterialProviderAsset.class, UpwardSpaceMaterialProviderAsset.CODEC)`
- **ctor** `register("Queue", QueueMaterialProviderAsset.class, QueueMaterialProviderAsset.CODEC)`
- **ctor** `register("SimpleHorizontal", SimpleHorizontalMaterialProviderAsset.class, SimpleHorizontalMaterialProviderAsset.CODEC)`
- **ctor** `register("Striped", StripedMaterialProviderAsset.class, StripedMaterialProviderAsset.CODEC)`
- **ctor** `register("FieldFunction", FieldFunctionMaterialProviderAsset.class, FieldFunctionMaterialProviderAsset.CODEC)`
- **ctor** `register("TerrainDensity", TerrainDensityMaterialProviderAsset.class, TerrainDensityMaterialProviderAsset.CODEC)`
- **ctor** `register("Weighted", WeightedMaterialProviderAsset.class, WeightedMaterialProviderAsset.CODEC)`
- **ctor** `register("SpaceAndDepth", SpaceAndDepthMaterialProviderAsset.class, SpaceAndDepthMaterialProviderAsset.CODEC)`
- **ctor** `register("Imported", ImportedMaterialProviderAsset.class, ImportedMaterialProviderAsset.CODEC)`
- **ctor** `register("ConstantThickness", ConstantThicknessLayerAsset.class, ConstantThicknessLayerAsset.CODEC)`
- **ctor** `register("NoiseThickness", NoiseThicknessAsset.class, NoiseThicknessAsset.CODEC)`
- **ctor** `register("RangeThickness", RangeThicknessAsset.class, RangeThicknessAsset.CODEC)`
- **ctor** `register("WeightedThickness", WeightedThicknessLayerAsset.class, WeightedThicknessLayerAsset.CODEC)`
- **ctor** `register("AndCondition", AndConditionAsset.class, AndConditionAsset.CODEC)`
- **ctor** `register("EqualsCondition", EqualsConditionAsset.class, EqualsConditionAsset.CODEC)`
- **ctor** `register("GreaterThanCondition", GreaterThanConditionAsset.class, GreaterThanConditionAsset.CODEC)`
- **ctor** `register("NotCondition", NotConditionAsset.class, NotConditionAsset.CODEC)`
- **ctor** `register("OrCondition", OrConditionAsset.class, OrConditionAsset.CODEC)`
- **ctor** `register("SmallerThanCondition", SmallerThanConditionAsset.class, SmallerThanConditionAsset.CODEC)`
- **ctor** `register("AlwaysTrueCondition", AlwaysTrueConditionAsset.class, AlwaysTrueConditionAsset.CODEC)`
- **ctor** `register("List", ListPositionProviderAsset.class, ListPositionProviderAsset.CODEC)`
- **ctor** `register("Mesh2D", Mesh2DPositionProviderAsset.class, Mesh2DPositionProviderAsset.CODEC)`
- **ctor** `register("Mesh3D", Mesh3DPositionProviderAsset.class, Mesh3DPositionProviderAsset.CODEC)`
- **ctor** `register("FieldFunction", FieldFunctionPositionProviderAsset.class, FieldFunctionPositionProviderAsset.CODEC)`
- **ctor** `register("Occurrence", FieldFunctionOccurrencePositionProviderAsset.class, FieldFunctionOccurrencePositionProviderAsset.CODEC)`
- **ctor** `register("Offset", OffsetPositionProviderAsset.class, OffsetPositionProviderAsset.CODEC)`
- **ctor** `register("Union", UnionPositionProviderAsset.class, UnionPositionProviderAsset.CODEC)`
- **ctor** `register("VerticalEliminator", VerticalEliminatorPositionProviderAsset.class, VerticalEliminatorPositionProviderAsset.CODEC)`
- **ctor** `register("Cache", CachedPositionProviderAsset.class, CachedPositionProviderAsset.CODEC)`
- **ctor** `register("BaseHeight", BaseHeightPositionProviderAsset.class, BaseHeightPositionProviderAsset.CODEC)`
- **ctor** `register("Imported", ImportedPositionProviderAsset.class, ImportedPositionProviderAsset.CODEC)`
- **ctor** `register("Anchor", AnchorPositionProviderAsset.class, AnchorPositionProviderAsset.CODEC)`
- **ctor** `register("Sphere", SpherePositionProviderAsset.class, SpherePositionProviderAsset.CODEC)`
- **ctor** `register("Mesh", MeshPointGeneratorAsset.class, MeshPointGeneratorAsset.CODEC)`
- **ctor** `register("FieldFunction", FieldFunctionAssignmentsAsset.class, FieldFunctionAssignmentsAsset.CODEC)`
- **ctor** `register("Sandwich", SandwichAssignmentsAsset.class, SandwichAssignmentsAsset.CODEC)`
- **ctor** `register("Weighted", WeightedAssignmentsAsset.class, WeightedAssignmentsAsset.CODEC)`
- **ctor** `register("Constant", ConstantAssignmentsAsset.class, ConstantAssignmentsAsset.CODEC)`
- **ctor** `register("Imported", ImportedAssignmentsAsset.class, ImportedAssignmentsAsset.CODEC)`
- **ctor** `register("Box", BoxPropAsset.class, BoxPropAsset.CODEC)`
- **ctor** `register("Imported", ImportedPropAsset.class, ImportedPropAsset.CODEC)`
- **ctor** `register("Union", UnionPropAsset.class, UnionPropAsset.CODEC)`
- **ctor** `register("Column", ColumnPropAsset.class, ColumnPropAsset.CODEC)`
- **ctor** `register("Cluster", ClusterPropAsset.class, ClusterPropAsset.CODEC)`
- **ctor** `register("Queue", QueuePropAsset.class, QueuePropAsset.CODEC)`
- **ctor** `register("Prefab", PrefabPropAsset.class, PrefabPropAsset.CODEC)`
- **ctor** `register("PondFiller", PondFillerPropAsset.class, PondFillerPropAsset.CODEC)`
- **ctor** `register("Density", DensityPropAsset.class, DensityPropAsset.CODEC)`
- **ctor** `register("Imported", ImportedDirectionalityAsset.class, ImportedDirectionalityAsset.CODEC)`
- **ctor** `register("Static", StaticDirectionalityAsset.class, StaticDirectionalityAsset.CODEC)`
- **ctor** `register("Random", RandomDirectionalityAsset.class, RandomDirectionalityAsset.CODEC)`
- **ctor** `register("Pattern", PatternDirectionalityAsset.class, PatternDirectionalityAsset.CODEC)`
- **ctor** `register("BlockType", MaterialPatternAsset.class, MaterialPatternAsset.CODEC)`
- **ctor** `register("BlockSet", BlockSetPatternAsset.class, BlockSetPatternAsset.CODEC)`
- **ctor** `register("Offset", OffsetPatternAsset.class, OffsetPatternAsset.CODEC)`
- **ctor** `register("Floor", FloorPatternAsset.class, FloorPatternAsset.CODEC)`
- **ctor** `register("Ceiling", CeilingPatternAsset.class, CeilingPatternAsset.CODEC)`
- **ctor** `register("Wall", WallPatternAsset.class, WallPatternAsset.CODEC)`
- **ctor** `register("Cuboid", CuboidPatternAsset.class, CuboidPatternAsset.CODEC)`
- **ctor** `register("And", AndPatternAsset.class, AndPatternAsset.CODEC)`
- **ctor** `register("Or", OrPatternAsset.class, OrPatternAsset.CODEC)`
- **ctor** `register("Not", NotPatternAsset.class, NotPatternAsset.CODEC)`
- **ctor** `register("Surface", SurfacePatternAsset.class, SurfacePatternAsset.CODEC)`
- **ctor** `register("Gap", GapPatternAsset.class, GapPatternAsset.CODEC)`
- **ctor** `register("FieldFunction", DensityPatternAsset.class, DensityPatternAsset.CODEC)`
- **ctor** `register("Imported", ImportedPatternAsset.class, ImportedPatternAsset.CODEC)`
- **ctor** `register("Constant", ConstantPatternAsset.class, ConstantPatternAsset.CODEC)`
- **ctor** `register("ColumnLinear", ColumnLinearScannerAsset.class, ColumnLinearScannerAsset.CODEC)`
- **ctor** `register("ColumnRandom", ColumnRandomScannerAsset.class, ColumnRandomScannerAsset.CODEC)`
- **ctor** `register("Origin", OriginScannerAsset.class, OriginScannerAsset.CODEC)`
- **ctor** `register("Area", AreaScannerAsset.class, AreaScannerAsset.CODEC)`
- **ctor** `register("Imported", ImportedScannerAsset.class, ImportedScannerAsset.CODEC)`
- **ctor** `register("Imported", ImportedCurveAsset.class, ImportedCurveAsset.CODEC)`
- **ctor** `register("Manual", ManualCurveAsset.class, ManualCurveAsset.CODEC)`
- **ctor** `register("DistanceExponential", DistanceExponentialCurveAsset.class, DistanceExponentialCurveAsset.CODEC)`
- **ctor** `register("DistanceS", DistanceSCurveAsset.class, DistanceSCurveAsset.CODEC)`
- **ctor** `register("Not", NotCurveAsset.class, NotCurveAsset.CODEC)`
- **ctor** `register("Multiplier", MultiplierCurveAsset.class, MultiplierCurveAsset.CODEC)`
- **ctor** `register("Sum", SumCurveAsset.class, SumCurveAsset.CODEC)`
- **ctor** `register("Inverter", InverterCurveAsset.class, InverterCurveAsset.CODEC)`
- **ctor** `register("Clamp", ClampCurveAsset.class, ClampCurveAsset.CODEC)`
- **ctor** `register("SmoothClamp", SmoothClampCurveAsset.class, SmoothClampCurveAsset.CODEC)`
- **ctor** `register("Min", MinCurveAsset.class, MinCurveAsset.CODEC)`
- **ctor** `register("Max", MinCurveAsset.class, MinCurveAsset.CODEC)`
- **ctor** `register("SmoothMin", SmoothMinCurveAsset.class, SmoothMinCurveAsset.CODEC)`
- **ctor** `register("SmoothMax", SmoothMaxCurveAsset.class, SmoothMaxCurveAsset.CODEC)`
- **ctor** `register("SmoothFloor", SmoothFloorCurveAsset.class, SmoothFloorCurveAsset.CODEC)`
- **ctor** `register("SmoothCeiling", SmoothCeilingCurveAsset.class, SmoothCeilingCurveAsset.CODEC)`
- **ctor** `register("Floor", FloorCurveAsset.class, FloorCurveAsset.CODEC)`
- **ctor** `register("Ceiling", CeilingCurveAsset.class, CeilingCurveAsset.CODEC)`
- **ctor** `register("Constant", ConstantCurveAsset.class, ConstantCurveAsset.CODEC)`
- **ctor** `register("CellValue", CellValueReturnTypeAsset.class, CellValueReturnTypeAsset.CODEC)`
- **ctor** `register("Curve", CurveReturnTypeAsset.class, CurveReturnTypeAsset.CODEC)`
- **ctor** `register("Distance", DistanceReturnTypeAsset.class, DistanceReturnTypeAsset.CODEC)`
- **ctor** `register("Distance2", Distance2ReturnTypeAsset.class, Distance2ReturnTypeAsset.CODEC)`
- **ctor** `register("Distance2Add", Distance2AddReturnTypeAsset.class, Distance2AddReturnTypeAsset.CODEC)`
- **ctor** `register("Distance2Sub", Distance2SubReturnTypeAsset.class, Distance2SubReturnTypeAsset.CODEC)`
- **ctor** `register("Distance2Mul", Distance2MulReturnTypeAsset.class, Distance2MulReturnTypeAsset.CODEC)`
- **ctor** `register("Distance2Div", Distance2DivReturnTypeAsset.class, Distance2DivReturnTypeAsset.CODEC)`
- **ctor** `register("Imported", ImportedReturnTypeAsset.class, ImportedReturnTypeAsset.CODEC)`
- **ctor** `register("Density", DensityReturnTypeAsset.class, DensityReturnTypeAsset.CODEC)`
- **ctor** `register("Euclidean", EuclideanDistanceFunctionAsset.class, EuclideanDistanceFunctionAsset.CODEC)`
- **ctor** `register("Manhattan", ManhattanDistanceFunctionAsset.class, ManhattanDistanceFunctionAsset.CODEC)`
- **ctor** `register("Constant", ConstantEnvironmentProviderAsset.class, ConstantEnvironmentProviderAsset.CODEC)`
- **ctor** `register("DensityDelimited", DensityDelimitedEnvironmentProviderAsset.class, DensityDelimitedEnvironmentProviderAsset.CODEC)`
- **ctor** `register("Constant", ConstantTintProviderAsset.class, ConstantTintProviderAsset.CODEC)`
- **ctor** `register("DensityDelimited", DensityDelimitedTintProviderAsset.class, DensityDelimitedTintProviderAsset.CODEC)`
- **ctor** `register("Constant", ConstantVectorProviderAsset.class, ConstantVectorProviderAsset.CODEC)`
- **ctor** `register("DensityGradient", DensityGradientVectorProviderAsset.class, DensityGradientVectorProviderAsset.CODEC)`
- **ctor** `register("Cache", CacheVectorProviderAsset.class, CacheVectorProviderAsset.CODEC)`
- **ctor** `register("Exported", ExportedVectorProviderAsset.class, ExportedVectorProviderAsset.CODEC)`
- **ctor** `register("Imported", ImportedVectorProviderAsset.class, ImportedVectorProviderAsset.CODEC)`
- **ctor** `register(LoadedAssetsEvent.class, DensityAsset.class, this::loadDensityAssets)`
- **ctor** `register(LoadedAssetsEvent.class, AssignmentsAsset.class, this::loadAssignmentsAssets)`
- **ctor** `register(LoadedAssetsEvent.class, BiomeAsset.class, this::loadBiomeAssets)`
- **ctor** `register(LoadedAssetsEvent.class, WorldStructureAsset.class, this::loadWorldStructureAssets)`
- **ctor** `register(LoadedAssetsEvent.class, SettingsAsset.class, this::loadSettingsAssets)`
- **ctor** `register(LoadedAssetsEvent.class, BlockMaskAsset.class, this::loadBlockMaskAssets)`
- **method** `void registerReloadListener(@Nonnull Runnable l)`  
  _public_
- **ctor** `remove(l)`
- **ctor** `run()`
- **ctor** `severe(msg)`
- **ctor** `triggerReloadListeners()`
- **ctor** `triggerReloadListeners()`
- **ctor** `triggerReloadListeners()`
- **ctor** `triggerReloadListeners()`
- **ctor** `triggerReloadListeners()`
- **ctor** `triggerReloadListeners()`
- **method** `void triggerReloadListeners()`  
  _private_
- **method** `void unregisterReloadListener(@Nonnull Runnable l)`  
  _public_

