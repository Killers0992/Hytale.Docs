# server/core/asset/type/blocktype/config/bench/CraftingBench.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/bench/CraftingBench.java`

## Types

### class `CraftingBench`

```java
public class CraftingBench extends Bench /* */
```

#### Fields

- `BenchCategory[] categories`  
  _protected_
- `BuilderCodec<CraftingBench> CODEC`  
  _final_
- `BuilderCodec<BenchCategory> CODEC`  
  _final_
- `BuilderCodec<BenchItemCategory> CODEC`  
  _final_
- `String diagram`  
  _protected_
- `return false`
- `return false`
- `String icon`  
  _protected_
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `String id`  
  _protected_
- `CraftingBench.BenchItemCategory[] itemCategories`  
  _protected_
- `String name`  
  _protected_
- `String name`  
  _protected_
- `int result`
- `return result`
- `int slots`  
  _protected_
- `boolean specialSlot`  
  _protected_
- `CraftingBench that`
- `return true`

#### Methods / Constructors

- **method** `public BenchCategory(String id, String name, String icon, CraftingBench.BenchItemCategory[] itemCategories)`
- **method** `protected BenchCategory()`
- **method** `public BenchItemCategory(String id, String name, String icon, String diagram, int slots, boolean specialSlot)`
- **method** `protected BenchItemCategory()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `BenchCategory[] getCategories()`  
  _public_
- **method** `String getDiagram()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `CraftingBench.BenchItemCategory[] getItemCategories()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `int getSlots()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `boolean isSpecialSlot()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `BenchCategory`

```java
static class BenchCategory
```

#### Fields

- `BuilderCodec<BenchCategory> CODEC`  
  _final_
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `CraftingBench.BenchItemCategory[] itemCategories`  
  _protected_
- `String name`  
  _protected_

#### Methods / Constructors

- **method** `public BenchCategory(String id, String name, String icon, CraftingBench.BenchItemCategory[] itemCategories)`
- **method** `protected BenchCategory()`
- **ctor** `build()`
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `CraftingBench.BenchItemCategory[] getItemCategories()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `String toString()`  
  _public_

### class `BenchItemCategory`

```java
static class BenchItemCategory
```

#### Fields

- `BuilderCodec<BenchItemCategory> CODEC`  
  _final_
- `String diagram`  
  _protected_
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `String name`  
  _protected_
- `int slots`  
  _protected_
- `boolean specialSlot`  
  _protected_

#### Methods / Constructors

- **method** `public BenchItemCategory(String id, String name, String icon, String diagram, int slots, boolean specialSlot)`
- **method** `protected BenchItemCategory()`
- **ctor** `build()`
- **method** `String getDiagram()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `int getSlots()`  
  _public_
- **method** `boolean isSpecialSlot()`  
  _public_
- **method** `String toString()`  
  _public_

