# builtin/deployables/interaction/SpawnDeployableAtHitLocationInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/interaction/SpawnDeployableAtHitLocationInteraction.java`

## Types

### class `SpawnDeployableAtHitLocationInteraction`

```java
public class SpawnDeployableAtHitLocationInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `InteractionChainData chainData`
- `BuilderCodec<SpawnDeployableAtHitLocationInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `DeployableConfig config`  
  _private_
- `InteractionChain contextChain`
- `return false`
- `Vector3f hitLocation`
- `Vector3f hitNormal`
- `Vector3f hitNormalVec`
- `Store<EntityStore> store`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getChain()`
- **ctor** `getChainData()`
- **ctor** `getCommandBuffer()`
- **ctor** `getStore()`
- **method** `boolean needsRemoteSync()`  
  _public_
- **method** `new Vector3f(hitNormal.x, hitNormal.y, hitNormal.z)`

