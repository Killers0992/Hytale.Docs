# server/core/modules/projectile/config/PhysicsConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/config/PhysicsConfig.java`

## Types

### interface `PhysicsConfig`

```java
public interface PhysicsConfig extends NetworkSerializable<PhysicsConfig> /* */
```

#### Fields

- `CodecMapCodec<PhysicsConfig> CODEC`  
  _final_

#### Methods / Constructors

- **method** `void apply(@Nonnull Holder<EntityStore> paramHolder, @Nullable Ref<EntityStore> paramRef, @Nonnull Vector3d paramVector3d, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor, boolean paramBoolean)`
- **method** `new CodecMapCodec("Type")`
- **method** `double getGravity()`  
  _default_

