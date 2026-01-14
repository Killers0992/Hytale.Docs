# server/core/inventory/transaction/Transaction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/transaction/Transaction.java`
- **Package:** `com.hypixel.hytale.server.core.inventory.transaction`

## Imports

- `com.hypixel.hytale.server.core.inventory.container.ItemContainer`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `Transaction`

```java
public interface Transaction
```

#### Methods / Constructors

- **method** `Transaction fromParent(ItemContainer paramItemContainer1, short paramShort, ItemContainer paramItemContainer2)`
- **method** `boolean succeeded()`
- **method** `Transaction toParent(ItemContainer paramItemContainer1, short paramShort, ItemContainer paramItemContainer2)`
- **method** `boolean wasSlotModified(short paramShort)`

