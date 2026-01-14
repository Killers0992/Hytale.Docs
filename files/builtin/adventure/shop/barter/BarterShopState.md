# builtin/adventure/shop/barter/BarterShopState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/barter/BarterShopState.java`

## Types

### class `BarterShopState`

```java
public class BarterShopState
```

#### Fields

- `BuilderCodec<BarterShopState> CODEC`  
  _final_
- `long currentCycle`
- `int[] currentStock`  
  _private_
- `LocalDateTime dateTime`
- `long daysSinceEpoch`
- `BsonDocument document`
- `ExtraInfo extraInfo`
- `return false`
- `return false`
- `return false`
- `Path file`
- `Path file`
- `int i`
- `int i`
- `int i`
- `BarterShopState instance`  
  _static_
- `return instance`
- `RefreshInterval interval`
- `RefreshInterval interval`
- `boolean isTodayRestockDay`
- `HytaleLogger LOGGER`  
  _final_
- `int[] newStock`
- `Instant nextRefresh`
- `Instant nextRefreshTime`  
  _private_
- `long nextRestockDaySinceEpoch`
- `Instant nextRestockInstant`
- `return nextRestockInstant`
- `ObjectArrayList<BarterTrade> objectArrayList`
- `Random random`
- `BarterTrade[] resolvedTrades`  
  _transient_
- `Long resolveSeed`  
  _private_
- `Path saveDirectory`  
  _static_
- `BuilderCodec<ShopInstanceState> SHOP_INSTANCE_CODEC`  
  _final_
- `ShopInstanceState> shopStates`
- `TradeSlot[] slots`
- `ShopInstanceState state`
- `return state`
- `ShopInstanceState state`
- `ShopInstanceState state`
- `ShopInstanceState state`
- `ShopInstanceState state`
- `boolean success`
- `return success`
- `BarterTrade[] trades`
- `BarterTrade[] trades`
- `BarterTrade[] trades`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `arraycopy(this.currentStock, 0, newStock, 0, this.currentStock.length)`
- **method** `new BarterShopState()`
- **method** `new BarterShopState()`
- **method** `new BarterShopState()`
- **method** `new BarterShopState()`
- **method** `new BarterShopState()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `Instant calculateNextScheduledRestock(@Nonnull Instant gameTime, int intervalDays, int restockHour)`  
  _static_
- **ctor** `catch(Exception e)`
- **ctor** `catch(IOException e)`
- **method** `void checkRefresh(BarterShopAsset asset, @Nonnull Instant gameTime)`  
  _public_
- **ctor** `checkRefresh(asset, gameTime)`
- **ctor** `checkRefresh(asset, gameTime)`
- **ctor** `checkRefresh(asset, gameTime)`
- **ctor** `clone()`
- **method** `boolean decrementStock(int tradeIndex, int quantity)`  
  _public_
- **ctor** `decrementStock(tradeIndex, quantity)`
- **method** `boolean executeTrade(BarterShopAsset asset, int tradeIndex, int quantity, @Nonnull Instant gameTime)`  
  _public_
- **method** `boolean expandStockIfNeeded(BarterShopAsset asset)`  
  _public_
- **ctor** `for(TradeSlot slot : slots)`
- **ctor** `for(int i = 0; i < trades.length; i++)`
- **ctor** `for(int i = 0; i < trades.length; i++)`
- **ctor** `for(int i = this.currentStock.length; i < trades.length; i++)`
- **ctor** `forEnclosingClass()`
- **method** `BarterShopState get()`  
  _static_
- **ctor** `get()`
- **method** `int[] getCurrentStock()`  
  _public_
- **ctor** `getMaxStock()`
- **ctor** `getMaxStock()`
- **ctor** `getMaxStock()`
- **method** `Instant getNextRefreshTime()`  
  _public_
- **ctor** `getNextRefreshTime()`
- **method** `ShopInstanceState getOrCreateShopState(BarterShopAsset asset, @Nonnull Instant gameTime)`  
  _public_
- **ctor** `getOrCreateShopState(asset, gameTime)`
- **ctor** `getOrCreateShopState(asset, gameTime)`
- **ctor** `getOrCreateShopState(asset, gameTime)`
- **ctor** `getOrCreateShopState(asset, gameTime)`
- **ctor** `getRefreshInterval()`
- **ctor** `getRefreshInterval()`
- **method** `BarterTrade[] getResolvedTrades(@Nonnull BarterShopAsset asset)`  
  _public_
- **ctor** `getResolvedTrades(asset)`
- **ctor** `getResolvedTrades(asset)`
- **ctor** `getResolvedTrades(asset)`
- **method** `BarterTrade[] getResolvedTrades(BarterShopAsset asset, @Nonnull Instant gameTime)`  
  _public_
- **ctor** `getResolvedTrades(asset)`
- **method** `Long getResolveSeed()`  
  _public_
- **method** `int getStock(int tradeIndex)`  
  _public_
- **method** `int[] getStockArray(BarterShopAsset asset, @Nonnull Instant gameTime)`  
  _public_
- **ctor** `getTradeSlots()`
- **method** `boolean hasStock(int tradeIndex, int quantity)`  
  _public_
- **ctor** `if(instance == null)`
- **ctor** `if(saveDirectory == null)`
- **ctor** `if(document != null)`
- **ctor** `if(saveDirectory == null || instance == null)`
- **ctor** `if(this.resolvedTrades != null)`
- **ctor** `if(this.resolveSeed == null)`
- **ctor** `if(slots == null || slots.length == 0)`
- **ctor** `if(this.currentStock.length != trades.length)`
- **ctor** `if(this.currentStock.length >= trades.length)`
- **ctor** `if(interval != null)`
- **ctor** `if(nextRefresh == null)`
- **ctor** `if(success)`
- **method** `void initialize(@Nonnull Path dataDirectory)`  
  _static_
- **ctor** `load()`
- **method** `void load()`  
  _static_
- **ctor** `log("Cannot load barter shop state: save directory not set")`
- **ctor** `log("No saved barter shop state found, starting fresh")`
- **ctor** `log("Failed to load barter shop state, starting fresh")`
- **ctor** `log("Saved barter shop state")`
- **ctor** `log("Failed to save barter shop state")`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `new ObjectArrayList()`
- **ctor** `ofInstant(gameTime, ZoneOffset.UTC)`
- **method** `new Random(seed)`
- **ctor** `readDocumentNow(file)`
- **method** `void resetStock(BarterShopAsset asset)`  
  _public_
- **method** `void resetStockAndResolve(@Nonnull BarterShopAsset asset)`  
  _public_
- **ctor** `resetStockAndResolve(asset)`
- **ctor** `resetStockAndResolve(asset)`
- **ctor** `resolve("barter_shop_state.json")`
- **ctor** `resolve("barter_shop_state.json")`
- **method** `BarterTrade[] resolveTradeSlots(@Nonnull BarterShopAsset asset, long seed)`  
  _static_
- **ctor** `return(this.currentStock[tradeIndex] >= quantity)`
- **method** `void save()`  
  _static_
- **ctor** `save()`
- **ctor** `save()`
- **ctor** `save()`
- **ctor** `save()`
- **ctor** `save()`
- **method** `void setNextRefreshTime(Instant time)`  
  _public_
- **method** `void setResolveSeed(Long seed)`  
  _public_
- **method** `public ShopInstanceState()`
- **method** `public ShopInstanceState(int tradeCount)`
- **method** `new ShopInstanceState()`
- **method** `void shutdown()`  
  _static_
- **ctor** `toArray(new BarterTrade[0])`
- **ctor** `toDays()`

### class `ShopInstanceState`

```java
static class ShopInstanceState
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

