# server/core/inventory/container/ItemContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/container/ItemContainer.java`

## Types

### class `ItemContainer`

```java
abstract class ItemContainer
```

### class `TempItemData`

```java
final class TempItemData extends Record
```

### class `ItemContainerChangeEvent`

```java
final class ItemContainerChangeEvent extends Record implements IEvent<Void>
```

#### Fields

- `ItemContainer container`  
  _final_
- `Transaction transaction`  
  _final_

#### Methods / Constructors

- **method** `ItemContainer container()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `public ItemContainerChangeEvent(ItemContainer container, Transaction transaction)`
- **method** `String toString()`  
  _public_
- **method** `Transaction transaction()`  
  _public_

