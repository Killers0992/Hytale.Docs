# server/core/registry/ClientFeatureRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/registry/ClientFeatureRegistry.java`

## Types

### class `ClientFeatureRegistry`

```java
public class ClientFeatureRegistry extends Registry<ClientFeatureRegistration>
```

#### Fields

- `ServerTags packet`

#### Methods / Constructors

- **method** `public ClientFeatureRegistry(@Nonnull List<BooleanConsumer> registrations, BooleanSupplier precondition, String preconditionMessage, PluginBase plugin)`
- **method** `ClientFeatureRegistration register(ClientFeature feature)`  
  _public_
- **ctor** `register(feature)`
- **method** `void registerClientTag(@Nonnull String tag)`  
  _public_
- **ctor** `super(registrations, precondition, preconditionMessage, ClientFeatureRegistration::new)`

