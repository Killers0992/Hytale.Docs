# server/core/registry/ClientFeatureRegistration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/registry/ClientFeatureRegistration.java`

## Types

### class `ClientFeatureRegistration`

```java
public class ClientFeatureRegistration extends Registration /* */
```

#### Fields

- `ClientFeature feature`  
  _final_

#### Methods / Constructors

- **method** `public ClientFeatureRegistration(@Nonnull ClientFeatureRegistration registration, BooleanSupplier isEnabled, Runnable unregister)`
- **method** `public ClientFeatureRegistration(ClientFeature feature)`
- **method** `public ClientFeatureRegistration(ClientFeature feature, BooleanSupplier isEnabled, Runnable unregister)`
- **method** `ClientFeature getFeature()`  
  _public_
- **ctor** `super(isEnabled, unregister)`
- **ctor** `this(registration.feature, isEnabled, unregister)`

