# builtin/adventure/shop/barter/BarterShopState$ShopInstanceState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/barter/BarterShopState$ShopInstanceState.java`

## Types

### class `ShopInstanceState`

```java
public class ShopInstanceState
```

#### Fields

- `int[] currentStock`  
  _private_
- `return false`
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int[] newStock`
- `Instant nextRefreshTime`  
  _private_
- `ObjectArrayList<BarterTrade> objectArrayList`
- `Random random`
- `BarterTrade[] resolvedTrades`  
  _transient_
- `Long resolveSeed`  
  _private_
- `TradeSlot[] slots`
- `BarterTrade[] trades`
- `BarterTrade[] trades`
- `BarterTrade[] trades`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `arraycopy(this.currentStock, 0, newStock, 0, this.currentStock.length)`
- **method** `boolean decrementStock(int tradeIndex, int quantity)`  
  _public_
- **method** `boolean expandStockIfNeeded(BarterShopAsset asset)`  
  _public_
- **ctor** `for(TradeSlot slot : slots)`
- **ctor** `for(int i = 0; i < trades.length; i++)`
- **ctor** `for(int i = 0; i < trades.length; i++)`
- **ctor** `for(int i = this.currentStock.length; i < trades.length; i++)`
- **method** `int[] getCurrentStock()`  
  _public_
- **ctor** `getMaxStock()`
- **ctor** `getMaxStock()`
- **ctor** `getMaxStock()`
- **method** `Instant getNextRefreshTime()`  
  _public_
- **method** `BarterTrade[] getResolvedTrades(@Nonnull BarterShopAsset asset)`  
  _public_
- **ctor** `getResolvedTrades(asset)`
- **ctor** `getResolvedTrades(asset)`
- **ctor** `getResolvedTrades(asset)`
- **method** `Long getResolveSeed()`  
  _public_
- **method** `int getStock(int tradeIndex)`  
  _public_
- **ctor** `getTradeSlots()`
- **method** `boolean hasStock(int tradeIndex, int quantity)`  
  _public_
- **ctor** `if(this.resolvedTrades != null)`
- **ctor** `if(this.resolveSeed == null)`
- **ctor** `if(slots == null || slots.length == 0)`
- **ctor** `if(this.currentStock.length != trades.length)`
- **ctor** `if(this.currentStock.length >= trades.length)`
- **method** `new ObjectArrayList()`
- **method** `new Random(seed)`
- **method** `void resetStock(BarterShopAsset asset)`  
  _public_
- **method** `void resetStockAndResolve(@Nonnull BarterShopAsset asset)`  
  _public_
- **method** `BarterTrade[] resolveTradeSlots(@Nonnull BarterShopAsset asset, long seed)`  
  _static_
- **ctor** `return(this.currentStock[tradeIndex] >= quantity)`
- **method** `void setNextRefreshTime(Instant time)`  
  _public_
- **method** `void setResolveSeed(Long seed)`  
  _public_
- **method** `public ShopInstanceState()`
- **method** `public ShopInstanceState(int tradeCount)`
- **ctor** `toArray(new BarterTrade[0])`

