# server/npc/instructions/RoleStateChange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/RoleStateChange.java`
- **Package:** `com.hypixel.hytale.server.npc.instructions`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.core.universe.world.World`
- `com.hypixel.hytale.server.npc.entities.NPCEntity`
- `com.hypixel.hytale.server.npc.movement.controllers.MotionController`
- `com.hypixel.hytale.server.npc.role.Role`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `RoleStateChange`

```java
public interface RoleStateChange
```

#### Methods / Constructors

- **method** `void loaded(Role role)`  
  _default_
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **method** `void registerWithSupport(Role role)`  
  _default_
- **method** `void removed(Role role)`  
  _default_
- **method** `void spawned(Role role)`  
  _default_
- **method** `void teleported(Role role, World from, World to)`  
  _default_
- **method** `void unloaded(Role role)`  
  _default_

