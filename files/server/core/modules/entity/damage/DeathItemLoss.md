# server/core/modules/entity/damage/DeathItemLoss.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DeathItemLoss.java`

## Types

### class `DeathItemLoss`

```java
public class DeathItemLoss
```

#### Fields

- `double amountLossPercentage`  
  _private_
- `BuilderCodec<DeathItemLoss> CODEC`  
  _final_
- `double durabilityLossPercentage`  
  _private_
- `ItemStack[] itemsLost`  
  _private_
- `DeathConfig.ItemsLossMode lossMode`  
  _private_
- `DeathItemLoss NO_LOSS_MODE`  
  _final_
- `return NO_LOSS_MODE`

#### Methods / Constructors

- **ctor** `build()`
- **method** `new DeathItemLoss(DeathConfig.ItemsLossMode.NONE, ItemStack.EMPTY_ARRAY, 0.0D, 0.0D)`
- **method** `private DeathItemLoss()`
- **method** `public DeathItemLoss(DeathConfig.ItemsLossMode lossMode, ItemStack[] itemsLost, double amountLossPercentage, double durabilityLossPercentage)`
- **method** `double getAmountLossPercentage()`  
  _public_
- **method** `double getDurabilityLossPercentage()`  
  _public_
- **method** `ItemStack[] getItemsLost()`  
  _public_
- **method** `DeathConfig.ItemsLossMode getLossMode()`  
  _public_
- **method** `DeathItemLoss noLossMode()`  
  _static_

