# server/core/modules/interaction/interaction/config/none/SelectInteraction$EntityMatcher.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/SelectInteraction$EntityMatcher.java`

## Types

### class `EntityMatcher`

```java
abstract class EntityMatcher implements NetworkSerializable<EntityMatcher> /* */
```

#### Fields

- `BuilderCodec<EntityMatcher> BASE_CODEC`  
  _final_
- `CodecMapCodec<EntityMatcher> CODEC`  
  _final_
- `boolean invert`  
  _protected_
- `EntityMatcher packet`
- `return packet`

#### Methods / Constructors

- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **method** `new EntityMatcher()`
- **method** `boolean test(Ref<EntityStore> attacker, Ref<EntityStore> target, CommandBuffer<EntityStore> commandBuffer)`  
  _final_
- **method** `boolean test0(Ref<EntityStore> paramRef1, Ref<EntityStore> paramRef2, CommandBuffer<EntityStore> paramCommandBuffer)`  
  _abstract_
- **method** `EntityMatcher toPacket()`  
  _public_

