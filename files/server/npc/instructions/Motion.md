# server/npc/instructions/Motion.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/Motion.java`
- **Package:** `com.hypixel.hytale.server.npc.instructions`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.component.Store`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.movement.Steering`
- `com.hypixel.hytale.server.npc.role.Role`
- `com.hypixel.hytale.server.npc.sensorinfo.InfoProvider`
- `com.hypixel.hytale.server.npc.util.IAnnotatedComponent`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `Motion`

```java
public interface Motion extends RoleStateChange, IAnnotatedComponent
```

#### Methods / Constructors

- **method** `void activate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **method** `boolean computeSteering(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, @Nullable InfoProvider paramInfoProvider, double paramDouble, @Nonnull Steering paramSteering, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void deactivate(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **method** `void preComputeSteering(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider provider, @Nonnull Store<EntityStore> store)`  
  _default_

