# server/npc/asset/builder/validators/ExistsIfParameterSetValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/ExistsIfParameterSetValidator.java`

## Types

### class `ExistsIfParameterSetValidator`

```java
public class ExistsIfParameterSetValidator extends Validator /* */
```

#### Fields

- `String attribute`  
  _final_
- `String parameter`  
  _final_

#### Methods / Constructors

- **method** `String errorMessage(String parameter, String attribute)`  
  _static_
- **method** `private ExistsIfParameterSetValidator(String parameter, String attribute)`
- **method** `new ExistsIfParameterSetValidator(parameter, attribute)`
- **ctor** `format("If %s is set, %s must be present", new Object[] { parameter, attribute })`
- **method** `ExistsIfParameterSetValidator withAttributes(String parameter, String attribute)`  
  _static_

