# builtin/adventure/objectives/systems/ObjectiveItemEntityRemovalSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/systems/ObjectiveItemEntityRemovalSystem.java`

## Types

### class `ObjectiveItemEntityRemovalSystem`

```java
public class ObjectiveItemEntityRemovalSystem extends HolderSystem<EntityStore>
```

#### Fields

- `ItemComponent> COMPONENT_TYPE`
- `ItemComponent itemComponent`
- `ItemStack itemStack`
- `UUID objectiveUUID`

#### Methods / Constructors

- **ctor** `cancelObjective(objectiveUUID, store)`
- **ctor** `getComponent(COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getFromMetadataOrNull(StartObjectiveInteraction.OBJECTIVE_UUID)`
- **ctor** `getItemStack()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

