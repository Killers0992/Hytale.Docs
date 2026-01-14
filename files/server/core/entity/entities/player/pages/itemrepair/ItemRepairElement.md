# server/core/entity/entities/player/pages/itemrepair/ItemRepairElement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/itemrepair/ItemRepairElement.java`

## Types

### class `ItemRepairElement`

```java
public class ItemRepairElement extends ChoiceElement
```

#### Fields

- `int durabilityPercentage`
- `ItemStack itemStack`  
  _protected_

#### Methods / Constructors

- **method** `void addButton(@Nonnull UICommandBuilder commandBuilder, UIEventBuilder eventBuilder, String selector, PlayerRef playerRef)`  
  _public_
- **ctor** `append("#ElementList", "Pages/ItemRepairElement.ui")`
- **method** `public ItemRepairElement(ItemStack itemStack, RepairItemInteraction interaction)`
- **ctor** `set(selector + " #Durability.Text", "" + durabilityPercentage + "%")`

