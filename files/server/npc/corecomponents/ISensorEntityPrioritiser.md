# server/npc/corecomponents/ISensorEntityPrioritiser.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/ISensorEntityPrioritiser.java`
- **Package:** `com.hypixel.hytale.server.npc.corecomponents`

## Imports

- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.component.Store`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.instructions.RoleStateChange`
- `com.hypixel.hytale.server.npc.role.Role`
- `com.hypixel.hytale.server.npc.util.IEntityByPriorityFilter`
- `java.util.List`

## Types

### interface `ISensorEntityPrioritiser`

```java
public interface ISensorEntityPrioritiser extends RoleStateChange
```

#### Methods / Constructors

- **method** `void buildProvidedFilters(List<IEntityFilter> paramList)`
- **method** `IEntityByPriorityFilter getNPCPrioritiser()`
- **method** `IEntityByPriorityFilter getPlayerPrioritiser()`
- **method** `Ref<EntityStore> pickTarget(Ref<EntityStore> paramRef1, Role paramRole, Vector3d paramVector3d, Ref<EntityStore> paramRef2, Ref<EntityStore> paramRef3, boolean paramBoolean, Store<EntityStore> paramStore)`
- **method** `boolean providesFilters()`

