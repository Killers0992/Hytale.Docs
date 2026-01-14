# builtin/hytalegenerator/density/nodes/SwitchDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/SwitchDensity.java`

## Types

### class `SwitchDensity`

```java
public class SwitchDensity extends Density
```

#### Fields

- `int contextSwitchState`
- `int i`
- `int i`
- `int i`
- `int i`
- `Density[] inputs`  
  _private_
- `Density node`
- `int[] switchStates`  
  _final_

#### Methods / Constructors

- **ctor** `arraycopy(inputs, 0, this.inputs, 0, inputs.length)`
- **ctor** `arraycopy(inputs, 0, this.inputs, 0, this.inputs.length)`
- **ctor** `for(int i = 0; i < switchStates.size()`
- **ctor** `for(int i = 0; i < this.switchStates.length; i++)`
- **ctor** `for(int i = 0; i < this.switchStates.length; i++)`
- **ctor** `for(int i = inputs.length; i < this.inputs.length; i++)`
- **ctor** `if(context == null)`
- **ctor** `if(this.switchStates[i] == contextSwitchState)`
- **ctor** `if(node == null)`
- **ctor** `if(inputs.length == 0)`
- **method** `else if(inputs.length < this.inputs.length)`
- **method** `new IllegalArgumentException("inputs and switch states have different sizes")`
- **ctor** `intValue()`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `public SwitchDensity(@Nonnull List<Density> inputs, @Nonnull List<Integer> switchStates)`
- **ctor** `toArray(this.inputs)`

