# builtin/adventure/farming/FarmingPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingPlugin.java`

## Types

### class `FarmingPlugin`

```java
public class FarmingPlugin extends JavaPlugin
```

#### Fields

- `BlockComponentChunk components`
- `CoopBlock> coopBlockStateComponentType`
- `CoopResidentComponent> coopResidentComponentType`
- `FarmingBlock farming`
- `FarmingBlock> farmingBlockComponentType`
- `FarmingBlockState> farmingBlockStateComponentType`
- `Int2ObjectMap<Holder<ChunkStore>> holders`
- `return instance`
- `FarmingPlugin instance`  
  _static_
- `TilledSoilBlock> tiledSoilBlockComponentType`

#### Methods / Constructors

- **method** `public FarmingPlugin(@Nonnull JavaPluginInit init)`
- **method** `FarmingPlugin get()`  
  _static_
- **method** `CoopBlock> getCoopBlockStateComponentType()`
- **method** `CoopResidentComponent> getCoopResidentComponentType()`
- **ctor** `getEntityHolders()`
- **method** `FarmingBlock> getFarmingBlockComponentType()`
- **method** `FarmingBlockState> getFarmingBlockStateComponentType()`
- **method** `TilledSoilBlock> getTiledSoilBlockComponentType()`
- **method** `void preventSpreadOnNew(ChunkPreLoadProcessEvent event)`  
  _static_
- **ctor** `register("UseCaptureCrate", UseCaptureCrateInteraction.class, UseCaptureCrateInteraction.CODEC)`
- **ctor** `register("Fertilizer", FertilizerGrowthModifierAsset.class, FertilizerGrowthModifierAsset.CODEC)`
- **ctor** `register("LightLevel", LightLevelGrowthModifierAsset.class, LightLevelGrowthModifierAsset.CODEC)`
- **ctor** `register("Water", WaterGrowthModifierAsset.class, WaterGrowthModifierAsset.CODEC)`
- **ctor** `registerComponent(TilledSoilBlock.class, "TilledSoil", TilledSoilBlock.CODEC)`
- **ctor** `registerComponent(FarmingBlock.class, "FarmingBlock", FarmingBlock.CODEC)`
- **ctor** `registerComponent(FarmingBlockState.class, "Farming", FarmingBlockState.CODEC)`
- **ctor** `registerComponent(CoopBlock.class, "Coop", CoopBlock.CODEC)`
- **ctor** `registerComponent(CoopResidentComponent.class, "CoopResident", CoopResidentComponent.CODEC)`
- **ctor** `registerGlobal(EventPriority.LAST, ChunkPreLoadProcessEvent.class, FarmingPlugin::preventSpreadOnNew)`
- **ctor** `setSpreadRate(0.0F)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

