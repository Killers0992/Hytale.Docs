# builtin/adventure/reputation/choices/ReputationRequirement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/choices/ReputationRequirement.java`

## Types

### class `ReputationRequirement`

```java
public class ReputationRequirement extends ChoiceRequirement /* */
```

#### Fields

- `BuilderCodec<ReputationRequirement> CODEC`  
  _final_
- `return false`
- `return false`
- `ReputationRank minReputationRank`
- `String minRequiredRankId`  
  _protected_
- `int playerReputationValue`
- `String reputationGroupId`  
  _protected_
- `ReputationPlugin reputationModule`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean canFulfillRequirement(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef)`  
  _public_
- **ctor** `get()`
- **ctor** `getAsset(this.minRequiredRankId)`
- **ctor** `getReputationValue(store, ref, this.reputationGroupId)`
- **method** `public ReputationRequirement(String reputationGroupId, String minRequiredRankId)`
- **method** `protected ReputationRequirement()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

