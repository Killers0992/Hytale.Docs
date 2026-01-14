# builtin/adventure/shop/barter/PoolTradeSlot.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/barter/PoolTradeSlot.java`

## Types

### class `PoolTradeSlot`

```java
public class PoolTradeSlot extends TradeSlot /* */
```

#### Fields

- `ObjectArrayList<WeightedTrade> available`
- `BuilderCodec<PoolTradeSlot> CODEC`  
  _final_
- `double cumulative`
- `int i`
- `int i`
- `return i`
- `ObjectArrayList<BarterTrade> objectArrayList`
- `double roll`
- `WeightedTrade selected`
- `int selectedIndex`
- `int slotCount`  
  _protected_
- `int toSelect`
- `< toSelect`
- `double totalWeight`
- `WeightedTrade[] trades`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < toSelect; i++)`
- **ctor** `for(WeightedTrade trade : trades)`
- **ctor** `for(int i = 0; i < trades.size()`
- **method** `int getPoolSlotCount()`  
  _public_
- **method** `int getSlotCount()`  
  _public_
- **method** `WeightedTrade[] getTrades()`  
  _public_
- **ctor** `getWeight()`
- **ctor** `getWeight()`
- **ctor** `if(this.trades.length == 0)`
- **ctor** `if(selectedIndex >= 0)`
- **ctor** `if(roll < cumulative)`
- **method** `new ObjectArrayList(this.slotCount)`
- **method** `new ObjectArrayList(this.trades.length)`
- **method** `public PoolTradeSlot(int slotCount, @Nonnull WeightedTrade[] trades)`
- **method** `protected PoolTradeSlot()`
- **ctor** `remove(selectedIndex)`
- **method** `List<BarterTrade> resolve(@Nonnull Random random)`  
  _public_
- **method** `int selectWeightedIndex(@Nonnull List<WeightedTrade> trades, @Nonnull Random random)`  
  _private_
- **method** `String toString()`  
  _public_

