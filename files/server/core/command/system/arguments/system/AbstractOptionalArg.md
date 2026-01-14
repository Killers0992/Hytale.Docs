# server/core/command/system/arguments/system/AbstractOptionalArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/AbstractOptionalArg.java`

## Types

### class `AbstractOptionalArg`

```java
abstract class AbstractOptionalArg extends Argument<Arg, DataType>, DataType> /* */ extends Argument<Arg, DataType> /* */
```

#### Fields

- `Set<String> aliases`  
  _final_
- `?>> availableOnlyIfAll`
- `?>> availableOnlyIfAllAbsent`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String permission`  
  _private_
- `boolean provided`
- `?>> requiredIf`
- `?>> requiredIfAbsent`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `AbstractOptionalArg(@Nonnull AbstractCommand commandRegisteredTo, @Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<DataType> argumentType)`
- **ctor** `add(dependent)`
- **method** `Arg addAliases(@Nonnull String... newAliases)`  
  _final_
- **ctor** `addAll(this.requiredIfAbsent, otherDependents)`
- **method** `boolean addDependencyArg(@Nonnull Set<AbstractOptionalArg<?, ?>> set, @Nullable Set<AbstractOptionalArg<?, ?>> oppositeSet, AbstractOptionalArg<?, ?> dependent, @Nullable AbstractOptionalArg<?, ?>... otherDependents)`  
  _private_
- **method** `Arg availableOnlyIfAll(@Nonnull AbstractOptionalArg<?, ?> dependent, @Nullable AbstractOptionalArg<?, ?>... otherDependents)`  
  _public_
- **method** `Arg availableOnlyIfAll(@Nonnull AbstractOptionalArg<?, ?> dependent)`  
  _public_
- **method** `Arg availableOnlyIfAllAbsent(@Nonnull AbstractOptionalArg<?, ?> dependent, @Nullable AbstractOptionalArg<?, ?>... otherDependents)`  
  _public_
- **method** `Arg availableOnlyIfAllAbsent(@Nonnull AbstractOptionalArg<?, ?> dependent)`  
  _public_
- **ctor** `for(String newAlias : newAliases)`
- **ctor** `for(AbstractOptionalArg<?, ?> otherDependent : otherDependents)`
- **ctor** `for(AbstractOptionalArg<?, ?> arg : this.requiredIf)`
- **ctor** `for(AbstractOptionalArg<?, ?> arg : this.requiredIfAbsent)`
- **ctor** `for(AbstractOptionalArg<?, ?> arg : this.availableOnlyIfAll)`
- **ctor** `for(AbstractOptionalArg<?, ?> arg : this.availableOnlyIfAllAbsent)`
- **method** `Set<String> getAliases()`  
  _public_
- **method** `DataType getDefaultValue()`
- **method** `String getPermission()`  
  _public_
- **method** `return getThis()`
- **method** `return getThis()`
- **method** `return getThis()`
- **method** `return getThis()`
- **method** `return getThis()`
- **method** `return getThis()`
- **method** `boolean hasPermission(@Nonnull CommandSender sender)`  
  _public_
- **ctor** `if(otherDependents != null)`
- **ctor** `if(!provided)`
- **ctor** `if(this.requiredIf != null)`
- **ctor** `if(this.requiredIfAbsent != null)`
- **ctor** `if(this.availableOnlyIfAll != null)`
- **ctor** `if(this.availableOnlyIfAllAbsent != null)`
- **method** `new IllegalStateException("Cannot change aliases for an argument after a command has already been registered")`
- **method** `new IllegalStateException("Cannot change argument dependencies after command has completed registration")`
- **method** `new IllegalStateException("Cannot change permissions after a command has already been registered")`
- **ctor** `provided(this)`
- **method** `Arg requiredIf(@Nonnull AbstractOptionalArg<?, ?> dependent, @Nullable AbstractOptionalArg<?, ?>... otherDependents)`  
  _public_
- **method** `Arg requiredIf(@Nonnull AbstractOptionalArg<?, ?> dependent)`  
  _public_
- **method** `Arg requiredIfAbsent(@Nonnull AbstractOptionalArg<?, ?> dependent, @Nullable AbstractOptionalArg<?, ?>... otherDependents)`  
  _public_
- **method** `Arg requiredIfAbsent(@Nonnull AbstractOptionalArg<?, ?> dependent)`  
  _public_
- **method** `Arg setPermission(@Nonnull String permission)`  
  _public_
- **ctor** `super(commandRegisteredTo, name, description, argumentType)`
- **ctor** `unmodifiableSet(this.aliases)`
- **method** `boolean verifyArgumentDependencies(@Nonnull CommandContext context, @Nonnull ParseResult parseResult)`  
  _public_

### interface `DefaultValueArgument`

```java
static interface DefaultValueArgument
```

#### Methods / Constructors

- **method** `DataType getDefaultValue()`

