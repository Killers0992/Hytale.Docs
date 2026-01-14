# server/npc/role/support/EntitySupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/EntitySupport.java`

## Types

### class `EntitySupport`

```java
public class EntitySupport
```

#### Fields

- `IComponentExecutionControl component`
- `List<IComponentExecutionControl> delayingComponents`  
  _final_
- `DisplayNameComponent displayNameComponent`
- `DisplayNameComponent displayNameComponent`
- `Message displayNameMessage`
- `Message displayNameMessage`
- `String[] displayNames`  
  _final_
- `return false`
- `return false`
- `EntityStatValue healthStat`
- `int i`
- `Nameplate nameplateComponent`
- `Nameplate nameplateComponent`
- `Instruction nextBodyMotionStep`  
  _protected_
- `Instruction nextHeadMotionStep`  
  _protected_
- `String nominatedDisplayName`  
  _protected_
- `NPCEntity parent`  
  _final_
- `StdScope scope`
- `return scope`
- `StdScope sensorScope`  
  _protected_
- `List<String> targetPlayerActiveTasks`  
  _protected_
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(task)`
- **ctor** `add(component)`
- **method** `void addTargetPlayerActiveTask(@Nonnull String task)`  
  _public_
- **ctor** `asPercentage()`
- **ctor** `clear()`
- **method** `void clearNextBodyMotionStep()`  
  _public_
- **method** `void clearNextHeadMotionStep()`  
  _public_
- **method** `void clearTargetPlayerActiveTasks()`  
  _public_
- **method** `StdScope createScope(@Nonnull NPCEntity entity)`  
  _static_
- **method** `public EntitySupport(NPCEntity parent, @Nonnull BuilderRole builder)`
- **ctor** `for(int i = 0; i < this.delayingComponents.size()`
- **ctor** `get(i)`
- **ctor** `getDisplayName()`
- **ctor** `getDisplayName()`
- **ctor** `getDisplayNames()`
- **method** `Instruction getNextBodyMotionStep()`  
  _public_
- **method** `Instruction getNextHeadMotionStep()`  
  _public_
- **method** `StdScope getSensorScope()`  
  _public_
- **ctor** `getSensorScope()`
- **method** `List<String> getTargetPlayerActiveTasks()`  
  _public_
- **method** `void handleNominatedDisplayName(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `if(this.nominatedDisplayName != null)`
- **ctor** `if(displayNameComponent != null)`
- **ctor** `if(displayName != null)`
- **ctor** `if(displayNameComponent != null)`
- **ctor** `if(displayName != null)`
- **ctor** `if(this.targetPlayerActiveTasks == null)`
- **ctor** `if(this.targetPlayerActiveTasks != null)`
- **method** `void nominateDisplayName(@Nonnull String displayName)`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void pickRandomDisplayName(@Nonnull Holder<EntityStore> holder, boolean override)`  
  _public_
- **method** `void pickRandomDisplayName(@Nonnull Ref<EntityStore> ref, boolean override, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void postRoleBuilt(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `void registerDelay(@Nonnull IComponentExecutionControl component)`  
  _public_
- **ctor** `remove(i)`
- **ctor** `setDisplayName(ref, this.nominatedDisplayName, componentAccessor)`
- **method** `void setDisplayName(@Nonnull Holder<EntityStore> holder, @Nonnull String displayName)`  
  _static_
- **ctor** `setDisplayName(holder, displayName, true)`
- **method** `void setDisplayName(@Nonnull Holder<EntityStore> holder, @Nullable String displayName, boolean override)`  
  _static_
- **method** `void setDisplayName(@Nonnull Ref<EntityStore> ref, @Nonnull String displayName, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setDisplayName(ref, displayName, true, componentAccessor)`
- **method** `void setDisplayName(@Nonnull Ref<EntityStore> ref, @Nullable String displayName, boolean override, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean setNextBodyMotionStep(Instruction step)`  
  _public_
- **method** `boolean setNextHeadMotionStep(Instruction step)`  
  _public_
- **ctor** `setRandomDisplayName(ref, this.displayNames, override, componentAccessor)`
- **method** `void setRandomDisplayName(@Nonnull Ref<EntityStore> ref, @Nullable String[] names, boolean override, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setText(displayName)`
- **ctor** `setText(displayName)`
- **method** `void tick(float dt)`  
  _public_

