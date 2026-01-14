# builtin/adventure/shop/barter/WeightedTrade.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/barter/WeightedTrade.java`

## Types

### class `WeightedTrade`

```java
public class WeightedTrade implements IWeightedElement /* */
```

#### Fields

- `BuilderCodec<WeightedTrade> CODEC`  
  _final_
- `WeightedTrade[] EMPTY_ARRAY`  
  _final_
- `BarterItemStack[] input`  
  _protected_
- `int max`
- `int min`
- `return min`
- `BarterItemStack output`  
  _protected_
- `int[] stockRange`  
  _protected_
- `String stockStr`
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `BarterItemStack[] getInput()`  
  _public_
- **method** `BarterItemStack getOutput()`  
  _public_
- **method** `int getStockMax()`  
  _public_
- **ctor** `getStockMax()`
- **method** `int getStockMin()`  
  _public_
- **ctor** `getStockMin()`
- **method** `return getStockMin()`
- **ctor** `getStockMin()`
- **method** `int[] getStockRange()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **method** `boolean hasStockRange()`  
  _public_
- **ctor** `if(min >= max)`
- **ctor** `nextInt(max - min + 1)`
- **method** `int resolveStock(@Nonnull Random random)`  
  _public_
- **ctor** `return(this.stockRange != null && this.stockRange.length == 2)`
- **method** `BarterTrade toBarterTrade(@Nonnull Random random)`  
  _public_
- **method** `BarterTrade toBarterTrade()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WeightedTrade(double weight, @Nonnull BarterItemStack output, @Nonnull BarterItemStack[] input, int stock)`
- **method** `public WeightedTrade(double weight, @Nonnull BarterItemStack output, @Nonnull BarterItemStack[] input, int stockMin, int stockMax)`
- **method** `protected WeightedTrade()`

