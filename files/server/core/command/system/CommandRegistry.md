# server/core/command/system/CommandRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/CommandRegistry.java`

## Types

### class `CommandRegistry`

```java
public class CommandRegistry extends Registry<CommandRegistration>
```

#### Fields

- `PluginBase plugin`  
  _final_

#### Methods / Constructors

- **ctor** `checkPrecondition()`
- **method** `public CommandRegistry(@Nonnull List<BooleanConsumer> registrations, BooleanSupplier precondition, String preconditionMessage, PluginBase plugin)`
- **method** `CommandRegistration registerCommand(@Nonnull AbstractCommand command)`  
  _public_
- **ctor** `super(registrations, precondition, preconditionMessage, CommandRegistration::new)`

