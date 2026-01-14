# server/core/command/commands/utility/lighting/LightingSendToggleCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/lighting/LightingSendToggleCommand.java`

## Types

### class `LightingSendToggleCommand`

```java
abstract class LightingSendToggleCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Boolean enabled`
- `OptionalArg<Boolean> enabledArg`  
  _final_
- `BooleanSupplier getter`  
  _final_
- `Boolean newValue`
- `Consumer<Boolean> setter`  
  _final_
- `String statusTranslationKey`  
  _final_

#### Methods / Constructors

- **ctor** `accept(newValue)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `protected LightingSendToggleCommand(@Nonnull String name, @Nonnull String description, @Nonnull String enabledDesc, @Nonnull String statusTranslationKey, @Nonnull BooleanSupplier getter, @Nonnull Consumer<Boolean> setter)`
- **ctor** `super(name, description)`

