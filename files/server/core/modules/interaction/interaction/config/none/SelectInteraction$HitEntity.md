# server/core/modules/interaction/interaction/config/none/SelectInteraction$HitEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/SelectInteraction$HitEntity.java`

## Types

### class `HitEntity`

```java
public class HitEntity implements NetworkSerializable<HitEntity> /* */
```

#### Fields

- `BuilderCodec<HitEntity> CODEC`  
  _final_
- `int i`
- `SelectInteraction.EntityMatcher[] matchers`  
  _protected_
- `String next`  
  _protected_
- `EntityMatcher[] protoMatchers`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.matchers.length; i++)`
- **method** `HitEntity toPacket()`  
  _public_
- **ctor** `toPacket()`

