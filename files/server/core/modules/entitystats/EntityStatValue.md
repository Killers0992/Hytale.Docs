# server/core/modules/entitystats/EntityStatValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatValue.java`

## Types

### class `EntityStatValue`

```java
public class EntityStatValue
```

#### Fields

- `float additive`
- `BuilderCodec<EntityStatValue> CODEC`  
  _final_
- `EntityStatValue[] EMPTY_ARRAY`  
  _final_
- `boolean hasAdditive`
- `boolean hasMultiplicative`
- `int i`
- `String id`  
  _private_
- `boolean ignoreInvulnerability`  
  _private_
- `int index`  
  _private_
- `float max`  
  _private_
- `float min`  
  _private_
- `boolean minMaxChanged`
- `Modifier modifier`
- `return modifier`
- `Modifier> modifiers`
- `float multiplicative`
- `return null`
- `return null`
- `Modifier oldModifier`
- `return oldModifier`
- `float oldValue`
- `EntityStatType.Regenerating[] regeneratingTypes`
- `RegeneratingValue[] regeneratingValues`  
  _private_
- `StaticModifier staticModifier`
- `float value`  
  _private_

#### Methods / Constructors

- **ctor** `apply(this.min)`
- **ctor** `apply(this.max)`
- **ctor** `applyModifier(modifier)`
- **method** `void applyModifier(@Nonnull Modifier modifier)`  
  _private_
- **method** `float asPercentage()`  
  _public_
- **ctor** `build()`
- **ctor** `clamp(newValue, this.min, this.max)`
- **ctor** `clamp(this.value, this.min, this.max)`
- **ctor** `compute(this.min, additive)`
- **ctor** `compute(this.min, multiplicative)`
- **ctor** `compute(this.max, additive)`
- **ctor** `compute(this.max, multiplicative)`
- **ctor** `computeModifiers(asset)`
- **method** `void computeModifiers(@Nonnull EntityStatType asset)`  
  _protected_
- **method** `public EntityStatValue(int index, @Nonnull EntityStatType asset)`
- **method** `protected EntityStatValue()`
- **ctor** `for(int i = 0; i < regeneratingTypes.length; i++)`
- **ctor** `for(Modifier.ModifierTarget target : Modifier.ModifierTarget.VALUES)`
- **method** `float get()`  
  _public_
- **ctor** `get(key)`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getId()`
- **method** `String getId()`  
  _public_
- **ctor** `getId()`
- **method** `boolean getIgnoreInvulnerability()`  
  _public_
- **ctor** `getIgnoreInvulnerability()`
- **method** `int getIndex()`  
  _public_
- **ctor** `getInitialValue()`
- **method** `float getMax()`  
  _public_
- **ctor** `getMax()`
- **method** `float getMin()`  
  _public_
- **ctor** `getMin()`
- **method** `Modifier getModifier(String key)`  
  _public_
- **method** `Modifier> getModifiers()`
- **ctor** `getRegenerating()`
- **method** `RegeneratingValue[] getRegeneratingValues()`  
  _public_
- **ctor** `if(this.modifiers != null)`
- **ctor** `if(modifier instanceof StaticModifier)`
- **ctor** `initializeRegenerating(asset)`
- **method** `void initializeRegenerating(@Nonnull EntityStatType entityStatType)`  
  _private_
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(key, modifier)`
- **method** `Modifier putModifier(String key, Modifier modifier)`  
  _protected_
- **method** `new RegeneratingValue(regeneratingTypes[i])`
- **ctor** `remove(key)`
- **method** `Modifier removeModifier(String key)`  
  _protected_
- **ctor** `return(minMaxChanged || this.value != oldValue)`
- **method** `float set(float newValue)`  
  _protected_
- **ctor** `switch(target)`
- **ctor** `synchronizeAsset(index, asset)`
- **method** `boolean synchronizeAsset(int index, @Nonnull EntityStatType asset)`  
  _public_
- **method** `String toString()`  
  _public_

