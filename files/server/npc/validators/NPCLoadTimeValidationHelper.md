# server/npc/validators/NPCLoadTimeValidationHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/validators/NPCLoadTimeValidationHelper.java`

## Types

### class `NPCLoadTimeValidationHelper`

```java
public class NPCLoadTimeValidationHelper
```

#### Fields

- `HashSet<String> evaluatedAnimations`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String fileName`  
  _final_
- `int hotbarSize`  
  _private_
- `int i`
- `int inventorySize`  
  _private_
- `boolean isAbstract`  
  _final_
- `boolean isVariant`  
  _private_
- `boolean missing`
- `int offHandSize`  
  _private_
- `boolean parentSensorOnce`  
  _private_
- `Set<String> prioritiserProvidedFilterTypes`  
  _private_
- `MotionController>> providedMotionControllerList`
- `MotionController>> providedMotionControllers`
- `MotionController>> requiredMotionControllers`
- `ArrayDeque<HashSet<String>> seenFilterStack`  
  _final_
- `HashSet<String> set`
- `Model spawnModel`  
  _final_
- `ArrayDeque<String> stateStack`  
  _final_
- `return true`
- `return true`
- `return true`
- `return true`
- `int validCount`
- `ValueStoreValidator valueStoreValidator`  
  _final_

#### Methods / Constructors

- **ctor** `add(clazz)`
- **ctor** `add(clazz)`
- **ctor** `add(filter)`
- **method** `void clearParentSensorOnce()`  
  _public_
- **method** `void clearPrioritiserProvidedFilterTypes()`  
  _public_
- **ctor** `contains(filter)`
- **ctor** `for(Class<? extends MotionController> requiredMotionController : this.requiredMotionControllers)`
- **ctor** `for(int i = 0; i < providedMotionControllerList.size()`
- **method** `String getCurrentStateName()`  
  _public_
- **method** `Model getSpawnModel()`  
  _public_
- **method** `ValueStoreValidator getValueStoreValidator()`  
  _public_
- **method** `boolean hasSeenFilter(String filter)`  
  _public_
- **ctor** `if(missing)`
- **ctor** `if(slot < 0)`
- **ctor** `if(slot < -1)`
- **method** `boolean isAbstract()`  
  _public_
- **method** `boolean isFilterExternallyProvided(String filter)`  
  _public_
- **method** `boolean isParentSensorOnce()`  
  _public_
- **method** `boolean isVariant()`  
  _public_
- **method** `public NPCLoadTimeValidationHelper(String fileName, Model spawnModel, boolean isAbstract)`
- **method** `new ObjectArrayList(this.providedMotionControllers)`
- **ctor** `peek()`
- **ctor** `peek()`
- **ctor** `pop()`
- **ctor** `pop()`
- **method** `void popCurrentStateName()`  
  _public_
- **method** `void popFilterSet()`  
  _public_
- **ctor** `push(currentStateName)`
- **method** `void pushCurrentStateName(@Nonnull String currentStateName)`  
  _public_
- **method** `void pushFilterSet()`  
  _public_
- **method** `void registerMotionControllerType(Class<? extends MotionController> clazz)`  
  _public_
- **method** `void requireMotionControllerType(Class<? extends MotionController> clazz)`  
  _public_
- **ctor** `requireNonNull(set, "A filter set must have been pushed before checking if a filter has been seen!")`
- **method** `void setInventorySizes(int inventorySize, int hotbarSize, int offHandSize)`  
  _public_
- **method** `void setIsVariant()`  
  _public_
- **method** `void setPrioritiserProvidedFilterTypes(Set<String> prioritiserProvidedFilterTypes)`  
  _public_
- **method** `void updateParentSensorOnce(boolean parentSensorOnce)`  
  _public_
- **method** `void validateAnimation(@Nullable String animation)`  
  _public_
- **method** `boolean validateHotbarHasSlot(int slot, String context, @Nonnull List<String> errors)`  
  _public_
- **method** `boolean validateInventoryHasSlot(int slot, String context, @Nonnull List<String> errors)`  
  _public_
- **method** `boolean validateMotionControllers(@Nonnull List<String> errors)`  
  _public_
- **method** `boolean validateOffHandHasSlot(int slot, String context, @Nonnull List<String> errors)`  
  _public_
- **method** `new ValueStoreValidator()`

