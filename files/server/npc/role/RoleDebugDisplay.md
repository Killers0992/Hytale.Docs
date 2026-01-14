# server/npc/role/RoleDebugDisplay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/RoleDebugDisplay.java`

## Types

### class `RoleDebugDisplay`

```java
public class RoleDebugDisplay
```

#### Fields

- `ActiveAnimationComponent activeAnimationComponent`
- `String[] activeAnimations`
- `String animationId`
- `BlockChunk blockChunkComponent`
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `String customString`
- `double dayProgress`
- `StringBuilder debugDisplay`  
  _protected_
- `RoleDebugDisplay debugDisplay`
- `return debugDisplay`
- `boolean debugDisplayAnim`  
  _protected_
- `boolean debugDisplayAnim`
- `boolean debugDisplayCustom`  
  _protected_
- `boolean debugDisplayCustom`
- `boolean debugDisplayFlock`  
  _protected_
- `boolean debugDisplayFlock`
- `boolean debugDisplayFreeSlots`  
  _protected_
- `boolean debugDisplayFreeSlots`
- `boolean debugDisplayHP`  
  _protected_
- `boolean debugDisplayHP`
- `boolean debugDisplayInternalId`  
  _protected_
- `boolean debugDisplayInternalId`
- `boolean debugDisplayLightLevel`  
  _protected_
- `boolean debugDisplayLightLevel`
- `boolean debugDisplayLockedTarget`  
  _protected_
- `boolean debugDisplayLockedTarget`
- `boolean debugDisplayName`  
  _protected_
- `boolean debugDisplayName`
- `boolean debugDisplayPathFinder`  
  _protected_
- `boolean debugDisplayPathFinder`
- `boolean debugDisplaySpeed`  
  _protected_
- `boolean debugDisplaySpeed`
- `boolean debugDisplayStamina`  
  _protected_
- `boolean debugDisplayStamina`
- `boolean debugDisplayState`  
  _protected_
- `boolean debugDisplayState`
- `boolean debugDisplayTime`  
  _protected_
- `boolean debugDisplayTime`
- `String displayPathfinderString`
- `EntityStatMap entityStatsComponent`
- `EntityStatMap entityStatsComponent`
- `FlockMembership flockMembershipComponent`
- `EntityStatValue healthValue`
- `int hotbarFreeSlots`
- `int i`
- `Inventory inventory`
- `int inventoryFreeSlots`
- `MarkedEntitySupport markedEntitySupport`
- `MovementStates movementStates`
- `Nameplate nameplateComponent`
- `NPCEntity npcComponent`
- `return null`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `String roleName`
- `String slotName`
- `EntityStatValue staminaValue`
- `double sunlightFactor`
- `NPCEntity targetNpcComponent`
- `PlayerRef targetPlayerRefComponent`
- `Ref<EntityStore> targetRef`
- `int targetSlotCount`
- `< targetSlotCount`
- `TransformComponent transformComponent`
- `Velocity velocityComponent`
- `World world`
- `WorldTimeResource worldTimeResource`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `append(" ")`
- **ctor** `append(" LDR")`
- **ctor** `append(" FLK")`
- **ctor** `append(" M:")`
- **ctor** `append(movementStates.idle ? 73 : 45)`
- **ctor** `append(movementStates.horizontalIdle ? 72 : 45)`
- **ctor** `append(movementStates.running ? 82 : 45)`
- **ctor** `append(movementStates.climbing ? 67 : 45)`
- **ctor** `append(movementStates.jumping ? 74 : 45)`
- **ctor** `append(movementStates.falling ? 70 : 45)`
- **ctor** `append(movementStates.crouching ? 99 : 45)`
- **ctor** `append(movementStates.flying ? 102 : 45)`
- **ctor** `append(movementStates.swimming ? 115 : 45)`
- **ctor** `append(movementStates.swimJumping ? 83 : 45)`
- **ctor** `append(movementStates.onGround ? 111 : 45)`
- **ctor** `append(movementStates.inFluid ? 119 : 45)`
- **ctor** `append(roleName)`
- **ctor** `append(displayPathfinderString)`
- **ctor** `append(' ')`
- **ctor** `append(customString)`
- **ctor** `append(inventoryFreeSlots)`
- **ctor** `append(" HP: N/A")`
- **ctor** `append(" Stamina: N/A")`
- **ctor** `appendStateName(this.debugDisplay)`
- **ctor** `contains(RoleDebugFlags.DisplayState)`
- **ctor** `contains(RoleDebugFlags.DisplayTime)`
- **ctor** `contains(RoleDebugFlags.DisplayFlock)`
- **ctor** `contains(RoleDebugFlags.DisplayAnim)`
- **ctor** `contains(RoleDebugFlags.DisplayTarget)`
- **ctor** `contains(RoleDebugFlags.DisplayLightLevel)`
- **ctor** `contains(RoleDebugFlags.DisplayCustom)`
- **ctor** `contains(RoleDebugFlags.DisplayFreeSlots)`
- **ctor** `contains(RoleDebugFlags.Pathfinder)`
- **ctor** `contains(RoleDebugFlags.DisplayHP)`
- **ctor** `contains(RoleDebugFlags.DisplayStamina)`
- **ctor** `contains(RoleDebugFlags.DisplaySpeed)`
- **ctor** `contains(RoleDebugFlags.DisplayName)`
- **ctor** `contains(RoleDebugFlags.DisplayInternalId)`
- **method** `RoleDebugDisplay create(@Nonnull EnumSet<RoleDebugFlags> debugFlags)`  
  _static_
- **method** `void display(@Nonnull Role role, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `for(int i = 0; i < targetSlotCount; i++)`
- **ctor** `getActiveAnimations()`
- **ctor** `getChunkRef()`
- **ctor** `getInventory()`
- **ctor** `getMarkedEntityRef(i)`
- **ctor** `getMarkedEntitySlotCount()`
- **ctor** `getMarkedEntitySupport()`
- **ctor** `getMovementStates()`
- **ctor** `getPosition()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getRoleName()`
- **ctor** `getSlotName(i)`
- **ctor** `getStore()`
- **ctor** `getSunlightFactor()`
- **ctor** `getWorld()`
- **ctor** `if(this.debugDisplayFlock)`
- **ctor** `if(flockMembershipComponent != null)`
- **ctor** `if(this.debugDisplayTime)`
- **ctor** `if(this.debugDisplayAnim)`
- **ctor** `if(this.debugDisplayLockedTarget)`
- **ctor** `if(targetRef == null)`
- **ctor** `if(targetPlayerRefComponent != null)`
- **method** `else if(targetNpcComponent != null)`
- **ctor** `if(this.debugDisplayLightLevel)`
- **ctor** `if(this.debugDisplayFreeSlots)`
- **ctor** `if(this.debugDisplayHP)`
- **ctor** `if(healthValue == null)`
- **ctor** `if(this.debugDisplayStamina)`
- **ctor** `if(staminaValue == null)`
- **ctor** `if(this.debugDisplaySpeed)`
- **ctor** `if(nameplateComponent != null)`
- **ctor** `pollDisplayCustomString()`
- **ctor** `pollDisplayPathfinderString()`
- **method** `new RoleDebugDisplay()`
- **ctor** `setLength(0)`
- **method** `new StringBuilder(20)`

