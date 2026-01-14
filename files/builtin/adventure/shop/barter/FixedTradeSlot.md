# builtin/adventure/shop/barter/FixedTradeSlot.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/barter/FixedTradeSlot.java`

## Types

### class `FixedTradeSlot`

```java
public class FixedTradeSlot extends TradeSlot /* */
```

#### Fields

- `BuilderCodec<FixedTradeSlot> CODEC`  
  _final_
- `BarterTrade trade`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public FixedTradeSlot(@Nonnull BarterTrade trade)`
- **method** `protected FixedTradeSlot()`
- **method** `int getSlotCount()`  
  _public_
- **method** `BarterTrade getTrade()`  
  _public_
- **method** `List<BarterTrade> resolve(@Nonnull Random random)`  
  _public_
- **ctor** `singletonList(this.trade)`
- **method** `String toString()`  
  _public_

