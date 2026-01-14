# server/npc/systems/NPCSystems$AddSpawnEntityEffectSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCSystems$AddSpawnEntityEffectSystem.java`

## Types

### class `AddSpawnEntityEffectSystem`

```java
public class AddSpawnEntityEffectSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `BalanceAsset balanceAsset`
- `String balanceAssetId`
- `EffectControllerComponent effectController`
- `EntityEffect entityEffect`
- `String entityEffectId`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Role role`

#### Methods / Constructors

- **method** `public AddSpawnEntityEffectSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **ctor** `getAsset(balanceAssetId)`
- **ctor** `getAsset(entityEffectId)`
- **ctor** `getBalanceAsset()`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getEntityEffect()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `if(role == null)`
- **ctor** `log()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`

