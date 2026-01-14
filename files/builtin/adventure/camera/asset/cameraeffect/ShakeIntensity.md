# builtin/adventure/camera/asset/cameraeffect/ShakeIntensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/cameraeffect/ShakeIntensity.java`

## Types

### class `ShakeIntensity`

```java
public class ShakeIntensity
```

#### Fields

- `AccumulationMode accumulationMode`  
  _protected_
- `BuilderCodec<ShakeIntensity> CODEC`  
  _final_
- `BuilderCodec<Modifier> CODEC`  
  _final_
- `AccumulationMode DEFAULT_ACCUMULATION_MODE`  
  _final_
- `float DEFAULT_CONTEXT_VALUE`  
  _final_
- `int i`
- `float[] input`  
  _private_
- `float inputMax`
- `float inputMin`
- `int length`
- `< length`
- `Modifier modifier`  
  _protected_
- `float[] output`  
  _private_
- `float outputMax`
- `float outputMin`
- `return outputMin`
- `return outputMin`
- `float value`  
  _protected_

#### Methods / Constructors

- **method** `float apply(float intensityContext)`  
  _public_
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `for(int i = 1; i < length; i++)`
- **method** `AccumulationMode getAccumulationMode()`  
  _public_
- **method** `Modifier getModifier()`  
  _public_
- **method** `float getValue()`  
  _public_
- **ctor** `if(intensityContext > inputMax)`
- **ctor** `mapToRange(intensityContext, inputMin, inputMax, outputMin, outputMax)`
- **ctor** `min(this.input.length, this.output.length)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Modifier`

```java
static class Modifier implements FloatUnaryOperator /* */
```

#### Fields

- `BuilderCodec<Modifier> CODEC`  
  _final_
- `int i`
- `float[] input`  
  _private_
- `float inputMax`
- `float inputMin`
- `int length`
- `< length`
- `float[] output`  
  _private_
- `float outputMax`
- `float outputMin`
- `return outputMin`
- `return outputMin`

#### Methods / Constructors

- **method** `float apply(float intensityContext)`  
  _public_
- **ctor** `build()`
- **ctor** `for(int i = 1; i < length; i++)`
- **ctor** `if(intensityContext > inputMax)`
- **ctor** `mapToRange(intensityContext, inputMin, inputMax, outputMin, outputMax)`
- **ctor** `min(this.input.length, this.output.length)`
- **method** `String toString()`  
  _public_

