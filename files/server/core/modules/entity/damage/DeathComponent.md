# server/core/modules/entity/damage/DeathComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DeathComponent.java`

## Types

### class `DeathComponent`

```java
public class DeathComponent implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<DeathComponent> CODEC`  
  _final_
- `DeathComponent death`
- `return death`
- `String deathCause`  
  _private_
- `Damage deathInfo`  
  _private_
- `Message deathMessage`  
  _private_
- `boolean displayDataOnDeathScreen`  
  _private_
- `InteractionChain interactionChain`  
  _private_
- `double itemsAmountLossPercentage`  
  _private_
- `double itemsDurabilityLossPercentage`  
  _private_
- `DeathConfig.ItemsLossMode itemsLossMode`  
  _private_
- `ItemStack[] itemsLostOnDeath`  
  _private_
- `boolean showDeathMenu`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `protected DeathComponent(@Nonnull Damage deathInfo)`
- **method** `new DeathComponent()`
- **method** `protected DeathComponent()`
- **method** `new DeathItemLoss(this.itemsLossMode, this.itemsLostOnDeath, this.itemsAmountLossPercentage, this.itemsDurabilityLossPercentage)`
- **method** `boolean displayDataOnDeathScreen()`  
  _public_
- **ctor** `getAsset(this.deathCause)`
- **method** `DeathComponent> getComponentType()`
- **method** `DamageCause getDeathCause()`  
  _public_
- **ctor** `getDeathComponentType()`
- **method** `Damage getDeathInfo()`  
  _public_
- **method** `DeathItemLoss getDeathItemLoss()`  
  _public_
- **method** `Message getDeathMessage()`  
  _public_
- **ctor** `getId()`
- **method** `InteractionChain getInteractionChain()`  
  _public_
- **method** `double getItemsAmountLossPercentage()`  
  _public_
- **method** `double getItemsDurabilityLossPercentage()`  
  _public_
- **method** `DeathConfig.ItemsLossMode getItemsLossMode()`  
  _public_
- **method** `ItemStack[] getItemsLostOnDeath()`  
  _public_
- **method** `boolean isShowDeathMenu()`  
  _public_
- **method** `void setDeathMessage(@Nullable Message deathMessage)`  
  _public_
- **method** `void setDisplayDataOnDeathScreen(boolean displayDataOnDeathScreen)`  
  _public_
- **method** `void setInteractionChain(@Nullable InteractionChain interactionChain)`  
  _public_
- **method** `void setItemsAmountLossPercentage(double itemsAmountLossPercentage)`  
  _public_
- **method** `void setItemsDurabilityLossPercentage(double itemsDurabilityLossPercentage)`  
  _public_
- **method** `void setItemsLossMode(DeathConfig.ItemsLossMode itemsLossMode)`  
  _public_
- **method** `void setItemsLostOnDeath(List<ItemStack> itemsLostOnDeath)`  
  _public_
- **method** `void setShowDeathMenu(boolean showDeathMenu)`  
  _public_
- **ctor** `toArray(x$0 -> new ItemStack[x$0])`
- **method** `void tryAddComponent(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, @Nonnull Damage damage)`  
  _static_
- **method** `void tryAddComponent(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Damage damage)`  
  _static_

