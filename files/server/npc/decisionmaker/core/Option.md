# server/npc/decisionmaker/core/Option.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/decisionmaker/core/Option.java`

## Types

### class `Option`

```java
abstract class Option
```

#### Fields

- `BuilderCodec<Option> ABSTRACT_CODEC`  
  _final_
- `double compensationFactor`
- `Condition condition`
- `Condition condition`
- `Condition condition`
- `return condition`
- `String[] conditions`  
  _protected_
- `String description`  
  _protected_
- `int i`
- `int index`  
  _final_
- `HytaleLogger.Api logContext`
- `NPCEntity npcComponent`
- `WeakReference<Condition> reference`  
  _private_
- `double result`
- `double score`
- `ConditionReference[] sortedConditions`  
  _protected_
- `UUIDComponent uuidComponent`
- `double weightCoefficient`  
  _protected_

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **ctor** `build()`
- **method** `double calculateUtility(int selfIndex, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer, @Nonnull EvaluationContext context)`  
  _public_
- **ctor** `calculateUtility(selfIndex, archetypeChunk, target, commandBuffer, context)`
- **method** `private ConditionReference(int index, @Nonnull Condition condition)`
- **ctor** `for(int i = 0; i < this.conditions.length; i++)`
- **ctor** `for(ConditionReference condition : this.sortedConditions)`
- **ctor** `for(ConditionReference condition : this.sortedConditions)`
- **ctor** `for(ConditionReference reference : this.sortedConditions)`
- **ctor** `get()`
- **method** `Condition get()`  
  _private_
- **ctor** `get()`
- **ctor** `getAsset(this.conditions[i])`
- **ctor** `getAsset(this.index)`
- **method** `String[] getConditions()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReference()`
- **method** `int getSimplicity()`  
  _private_
- **ctor** `getSimplicity()`
- **method** `double getWeightCoefficient()`  
  _public_
- **ctor** `if(condition == null)`
- **method** `new IllegalStateException("Condition '" + this.conditions[i] + "' does not exist!")`
- **method** `void setupNPC(Role role)`  
  _public_
- **ctor** `setupNPC(role)`
- **method** `void setupNPC(Holder<EntityStore> holder)`  
  _public_
- **ctor** `setupNPC(holder)`
- **method** `void sortConditions()`  
  _public_
- **method** `String toString()`  
  _public_

### class `ConditionReference`

```java
static class ConditionReference
```

#### Fields

- `Condition condition`
- `return condition`
- `int index`  
  _final_
- `WeakReference<Condition> reference`  
  _private_

#### Methods / Constructors

- **method** `private ConditionReference(int index, @Nonnull Condition condition)`
- **method** `Condition get()`  
  _private_
- **ctor** `get()`
- **ctor** `getAsset(this.index)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **method** `int getSimplicity()`  
  _private_
- **ctor** `getSimplicity()`
- **ctor** `if(condition == null)`

