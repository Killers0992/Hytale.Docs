# server/npc/corecomponents/world/ActionMakePath.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionMakePath.java`

## Types

### class `ActionMakePath`

```java
public class ActionMakePath extends ActionBase
```

#### Fields

- `boolean built`  
  _protected_
- `HeadRotation headRotationComponent`
- `NPCEntity npcComponent`
- `IPath<SimplePathWaypoint> path`
- `TransientPathDefinition pathDefinition`  
  _final_
- `TransformComponent transformComponent`
- `return true`

#### Methods / Constructors

- **method** `public ActionMakePath(@Nonnull BuilderActionMakePath builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getPath(support)`
- **ctor** `setTransientPath(path)`

