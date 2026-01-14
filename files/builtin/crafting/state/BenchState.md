# builtin/crafting/state/BenchState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/state/BenchState.java`

## Types

### class `BenchState`

```java
public class BenchState extends BlockState /* */ implements DestroyableBlockState /* */ implements DestroyableBlockState /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `String baseBlockKey`
- `BlockType baseBlockType`
- `return baseBlockType`
- `Bench bench`  
  _protected_
- `BuilderCodec<BenchState> CODEC`  
  _static_
- `BlockType currentBlockType`
- `Vector3d dropPosition`
- `Store<EntityStore> entityStore`
- `return false`
- `return false`
- `int tierLevel`  
  _private_
- `return true`
- `ItemStack[] upgradeItems`  
  _protected_
- `World world`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.0D, 0.5D)`
- **method** `void addUpgradeItems(List<ItemStack> consumed)`  
  _public_
- **ctor** `build()`
- **ctor** `dropUpgradeItems()`
- **method** `void dropUpgradeItems()`  
  _private_
- **ctor** `dropUpgradeItems()`
- **ctor** `getAsset(baseBlockKey)`
- **method** `BlockType getBaseBlockType()`  
  _public_
- **ctor** `getBench()`
- **method** `Bench getBench()`  
  _public_
- **ctor** `getBlockType()`
- **ctor** `getDefaultStateKey()`
- **method** `BenchUpgradeRequirement getNextLevelUpgradeMaterials()`  
  _public_
- **ctor** `getStore()`
- **method** `int getTierLevel()`  
  _public_
- **method** `String getTierStateName()`  
  _public_
- **ctor** `getUpgradeRequirement(this.tierLevel)`
- **ctor** `getWorld()`
- **ctor** `if(this.bench == null)`
- **ctor** `if(this.upgradeItems.length > 0)`
- **ctor** `if(arrayOfHolder.length > 0)`
- **ctor** `if(this.tierLevel != newTierLevel)`
- **method** `boolean initialize(@Nonnull BlockType blockType)`  
  _public_
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **method** `void onDestroy()`  
  _public_
- **ctor** `onTierLevelChange()`
- **method** `void onTierLevelChange()`  
  _protected_
- **method** `void setTierLevel(int newTierLevel)`  
  _public_
- **ctor** `toArray(x$0 -> new ItemStack[x$0])`

