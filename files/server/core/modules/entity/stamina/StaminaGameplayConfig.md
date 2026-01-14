# server/core/modules/entity/stamina/StaminaGameplayConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/stamina/StaminaGameplayConfig.java`

## Types

### class `StaminaGameplayConfig`

```java
public class StaminaGameplayConfig
```

#### Fields

- `BuilderCodec<StaminaGameplayConfig> CODEC`  
  _final_
- `BuilderCodec<SprintRegenDelayConfig> CODEC`  
  _final_
- `String ID`  
  _final_
- `SprintRegenDelayConfig sprintRegenDelay`  
  _protected_
- `String statId`  
  _protected_
- `int statIndex`  
  _protected_
- `float statValue`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `int getIndex()`  
  _public_
- **method** `SprintRegenDelayConfig getSprintRegenDelay()`  
  _public_
- **method** `float getValue()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `SprintRegenDelayConfig`

```java
static class SprintRegenDelayConfig
```

#### Fields

- `BuilderCodec<SprintRegenDelayConfig> CODEC`  
  _final_
- `String statId`  
  _protected_
- `int statIndex`  
  _protected_
- `float statValue`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getIndex()`  
  _public_
- **method** `float getValue()`  
  _public_
- **method** `String toString()`  
  _public_

