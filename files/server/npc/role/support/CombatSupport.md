# server/npc/role/support/CombatSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/CombatSupport.java`

## Types

### class `CombatSupport`

```java
public class CombatSupport
```

#### Fields

- `InteractionChain activeAttack`  
  _protected_
- `String AIMING_REFERENCE_TAG`  
  _final_
- `int AIMING_REFERENCE_TAG_INDEX`  
  _final_
- `String ATTACK_TAG`  
  _final_
- `int ATTACK_TAG_INDEX`  
  _final_
- `int attackOverrideIndex`  
  _protected_
- `List<String> attackOverrides`  
  _final_
- `double attackPause`  
  _protected_
- `String BLOCK_TAG`  
  _final_
- `int BLOCK_TAG_INDEX`  
  _final_
- `boolean dealFriendlyDamage`  
  _protected_
- `boolean disableDamageFlock`  
  _final_
- `int[] disableDamageGroups`  
  _final_
- `EntityGroup entityGroupComponent`
- `return false`
- `Ref<EntityStore> flockReference`
- `boolean friendlyDamage`
- `int index`
- `String MELEE_TAG`  
  _final_
- `int MELEE_TAG_INDEX`  
  _final_
- `NPCEntity npcComponent`
- `return null`
- `NPCEntity parent`  
  _final_
- `String RANGED_TAG`  
  _final_
- `int RANGED_TAG_INDEX`  
  _final_

#### Methods / Constructors

- **ctor** `add(attackSequence)`
- **method** `void addAttackOverride(String attackSequence)`  
  _public_
- **ctor** `clear()`
- **method** `void clearAttackOverrides()`  
  _public_
- **method** `public CombatSupport(NPCEntity parent, @Nonnull BuilderRole builder, @Nonnull BuilderSupport support)`
- **ctor** `get(index)`
- **method** `boolean getCanCauseDamage(@Nonnull Ref<EntityStore> attackerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getDisableDamageGroups(support)`
- **method** `int[] getDisableDamageGroups()`  
  _public_
- **method** `String getNextAttackOverride()`  
  _public_
- **ctor** `getOrCreateTagIndex("Attack")`
- **ctor** `getOrCreateTagIndex("AimingReference")`
- **ctor** `getOrCreateTagIndex("Attack=Melee")`
- **ctor** `getOrCreateTagIndex("Attack=Ranged")`
- **ctor** `getOrCreateTagIndex("Attack=Block")`
- **ctor** `if(this.attackPause > 0.0D)`
- **ctor** `if(this.disableDamageFlock)`
- **ctor** `if(flockReference != null)`
- **ctor** `if(npcComponent != null)`
- **method** `boolean isDealingFriendlyDamage()`  
  _public_
- **ctor** `isDealingFriendlyDamage()`
- **ctor** `isDisableDamageFlock()`
- **method** `boolean isExecutingAttack()`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `return(this.attackPause > 0.0D || this.activeAttack != null)`
- **method** `void setExecutingAttack(InteractionChain chain, boolean damageFriendlies, double attackPause)`  
  _public_
- **method** `void tick(double dt)`  
  _public_

