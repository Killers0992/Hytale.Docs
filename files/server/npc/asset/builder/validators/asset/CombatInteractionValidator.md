# server/npc/asset/builder/validators/asset/CombatInteractionValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/asset/CombatInteractionValidator.java`

## Types

### class `CombatInteractionValidator`

```java
public class CombatInteractionValidator extends AssetValidator /* */
```

#### Fields

- `Set<String> aimingReferenceInteractions`
- `Set<String> aimingReferenceTags`
- `boolean assetExists`  
  _private_
- `RootInteraction> assetMap`
- `boolean attackTag`  
  _private_
- `boolean blockTag`
- `ListCollector<Object> collector`
- `Interaction>> DISALLOWED_INTERACTION_TYPES`
- `List<String> disallowedInteractions`  
  _final_
- `return false`
- `RootInteraction interaction`
- `boolean meleeTag`
- `return null`
- `boolean onlyOneAimingReference`  
  _private_
- `boolean onlyOneAttackType`  
  _private_
- `boolean rangedTag`
- `StringBuilder sb`
- `return true`

#### Methods / Constructors

- **ctor** `append("\" which:")`
- **ctor** `append("\" tag")`
- **ctor** `append(" tags")`
- **ctor** `clear()`
- **method** `private CombatInteractionValidator(EnumSet<AssetValidator.Config> config)`
- **method** `new CombatInteractionValidator()`
- **method** `new CombatInteractionValidator(config)`
- **method** `private CombatInteractionValidator()`
- **method** `String errorMessage(String value, String attribute)`  
  _public_
- **ctor** `getAsset(value)`
- **ctor** `getAssetMap()`
- **method** `String getAssetName()`  
  _public_
- **method** `String getDomain()`  
  _public_
- **ctor** `getKeysForTag(CombatSupport.AIMING_REFERENCE_TAG_INDEX)`
- **ctor** `getSimpleName()`
- **method** `new ObjectArrayList()`
- **ctor** `of(BreakBlockInteraction.class, PlaceBlockInteraction.class, ChangeBlockInteraction.class, MovementConditionInteraction.class)`
- **method** `CombatInteractionValidator required()`  
  _static_
- **ctor** `return(!rangedTag && !blockTag)`
- **ctor** `super(config)`
- **method** `boolean test(String value)`  
  _public_
- **ctor** `testAttackTag(interaction)`
- **method** `boolean testAttackTag(@Nonnull RootInteraction interaction)`  
  _static_
- **ctor** `testOnlyOneAttackType(interaction)`
- **method** `boolean testOnlyOneAttackType(@Nonnull RootInteraction interaction)`  
  _static_
- **ctor** `toString()`
- **method** `CombatInteractionValidator withConfig(EnumSet<AssetValidator.Config> config)`  
  _static_

