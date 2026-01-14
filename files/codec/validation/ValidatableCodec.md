# codec/validation/ValidatableCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/validation/ValidatableCodec.java`

## Types

### interface `ValidatableCodec`

```java
public interface ValidatableCodec extends Codec<T>
```

#### Fields

- `ValidatableCodec<?> validatableCodec`
- `WrappedCodec<?> wrappedCodec`

#### Methods / Constructors

- **ctor** `getChildCodec()`
- **ctor** `if(codec instanceof WrappedCodec)`
- **ctor** `if(codec instanceof ValidatableCodec)`
- **method** `void validate(T paramT, ExtraInfo paramExtraInfo)`
- **method** `void validateDefaults(ExtraInfo paramExtraInfo, Set<Codec<?>> paramSet)`
- **method** `void validateDefaults(Codec<?> codec, ExtraInfo extraInfo, Set<Codec<?>> tested)`  
  _static_
- **ctor** `validateDefaults(extraInfo, tested)`
- **ctor** `while(codec != null)`

