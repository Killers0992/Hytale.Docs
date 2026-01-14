# builtin/crafting/component/CraftingManager$BenchUpgradingJob.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/component/CraftingManager$BenchUpgradingJob.java`

## Types

### class `BenchUpgradingJob`

```java
class BenchUpgradingJob
```

#### Fields

- `float lastSentPercent`  
  _private_
- `float timeSeconds`  
  _final_
- `float timeSecondsCompleted`  
  _private_
- `BenchWindow window`  
  _final_

#### Methods / Constructors

- **method** `private BenchUpgradingJob(@Nonnull BenchWindow window, float timeSeconds)`
- **method** `float computeLoadingPercent()`  
  _public_
- **ctor** `min(this.timeSecondsCompleted / this.timeSeconds, 1.0F)`
- **method** `String toString()`  
  _public_

