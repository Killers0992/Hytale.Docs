# server/core/modules/interaction/interaction/config/client/WieldingInteraction$AngledWielding.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/WieldingInteraction$AngledWielding.java`

## Types

### class `AngledWielding`

```java
public class AngledWielding implements NetworkSerializable<AngledWielding> /* */
```

#### Fields

- `float angleDistanceRad`  
  _protected_
- `float angleRad`  
  _protected_
- `BuilderCodec<AngledWielding> CODEC`  
  _final_
- `Int2FloatMap damageModifiers`  
  _transient_
- `Object2FloatMap<String> damageModifiersRaw`  
  _protected_
- `Object2DoubleMap.Entry<String> entry`
- `Object2FloatMap.Entry<String> entry`
- `int index`
- `int index`
- `Int2DoubleMap knockbackModifiers`  
  _transient_
- `Object2DoubleMap<String> knockbackModifiersRaw`  
  _protected_
- `ObjectIterator<Object2DoubleMap.Entry<String>> objectIterator`
- `ObjectIterator<Object2FloatMap.Entry<String>> objectIterator`
- `AngledWielding packet`
- `return packet`

#### Methods / Constructors

- **ctor** `afterDecode(o -> { if (o.knockbackModifiersRaw != null)`
- **method** `new AngledWielding()`
- **ctor** `build()`
- **method** `double getAngleDistanceRad()`  
  _public_
- **method** `double getAngleRad()`  
  _public_
- **method** `Int2FloatMap getDamageModifiers()`  
  _public_
- **method** `Int2DoubleMap getKnockbackModifiers()`  
  _public_
- **ctor** `if(o.damageModifiersRaw != null)`
- **method** `new Int2DoubleOpenHashMap()`
- **method** `new Int2FloatOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `AngledWielding toPacket()`  
  _public_

