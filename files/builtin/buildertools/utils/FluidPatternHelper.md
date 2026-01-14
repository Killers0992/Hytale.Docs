# builtin/buildertools/utils/FluidPatternHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/utils/FluidPatternHelper.java`

## Types

### class `FluidPatternHelper`

```java
final class FluidPatternHelper
```

#### Fields

- `Fluid fluid`
- `int fluidId`  
  _final_
- `int fluidId`
- `String fluidKey`
- `byte fluidLevel`  
  _final_
- `Interaction interaction`
- `String> interactions`
- `Item item`
- `byte maxLevel`
- `return null`
- `return null`
- `return null`
- `return null`
- `PlaceFluidInteraction placeFluidInteraction`
- `RootInteraction rootInteraction`
- `String secondaryRootId`

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int fluidId()`  
  _public_
- **method** `public FluidInfo(int fluidId, byte fluidLevel)`
- **method** `new FluidInfo(fluidId, maxLevel)`
- **method** `byte fluidLevel()`  
  _public_
- **ctor** `get(InteractionType.Secondary)`
- **ctor** `getAsset(itemKey)`
- **ctor** `getAsset(secondaryRootId)`
- **ctor** `getAsset(interactionId)`
- **ctor** `getAsset(fluidId)`
- **method** `FluidInfo getFluidInfo(@Nonnull String itemKey)`  
  _static_
- **method** `return getFluidInfo(blockTypeKey)`
- **method** `FluidInfo getFluidInfoFromBlockType(@Nonnull String blockTypeKey)`  
  _static_
- **ctor** `getFluidKey()`
- **ctor** `getIndex(fluidKey)`
- **ctor** `getInteractions()`
- **method** `int hashCode()`  
  _final_
- **ctor** `if(item == null)`
- **ctor** `if(secondaryRootId == null)`
- **ctor** `if(rootInteraction == null)`
- **ctor** `if(interaction instanceof PlaceFluidInteraction)`
- **ctor** `if(fluidKey != null)`
- **ctor** `if(fluidId >= 0)`
- **method** `boolean isFluidItem(@Nonnull String itemKey)`  
  _static_
- **method** `String toString()`  
  _final_

### class `FluidInfo`

```java
final class FluidInfo extends Record
```

#### Fields

- `int fluidId`  
  _final_
- `byte fluidLevel`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int fluidId()`  
  _public_
- **method** `public FluidInfo(int fluidId, byte fluidLevel)`
- **method** `byte fluidLevel()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `String toString()`  
  _final_

