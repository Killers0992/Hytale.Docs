# registry/Registry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/registry/Registry.java`

## Types

### class `Registry`

```java
abstract class Registry extends Registration> /* */
```

#### Fields

- `boolean enabled`  
  _private_
- `BooleanSupplier precondition`  
  _final_
- `String preconditionMessage`  
  _final_
- `BooleanConsumer reg`
- `List<BooleanConsumer> registrations`  
  _final_
- `List<BooleanConsumer> unmodifiableRegistrations`  
  _final_
- `RegistrationWrapFunction<T> wrappingFunction`  
  _final_

#### Methods / Constructors

- **ctor** `add(reg)`
- **method** `void checkPrecondition()`  
  _protected_
- **method** `void enable()`  
  _public_
- **method** `List<BooleanConsumer> getRegistrations()`  
  _public_
- **ctor** `if(!this.enabled)`
- **method** `new IllegalStateException(this.preconditionMessage)`
- **method** `new IllegalStateException("Registry is not enabled!")`
- **method** `boolean isEnabled()`  
  _public_
- **method** `T register(@Nonnull T registration)`  
  _public_
- **method** `protected Registry(@Nonnull List<BooleanConsumer> registrations, @Nonnull BooleanSupplier precondition, String preconditionMessage, @Nonnull RegistrationWrapFunction<T> wrappingFunction)`
- **ctor** `remove(reg)`
- **method** `void shutdown()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableList(registrations)`
- **ctor** `unregister()`
- **ctor** `unregister()`
- **ctor** `unregister()`
- **method** `T wrap(T param1T, BooleanSupplier param1BooleanSupplier, Runnable param1Runnable)`

### interface `RegistrationWrapFunction`

```java
static interface RegistrationWrapFunction extends Registration>
```

#### Methods / Constructors

- **method** `T wrap(T param1T, BooleanSupplier param1BooleanSupplier, Runnable param1Runnable)`

