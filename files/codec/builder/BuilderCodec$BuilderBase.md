# codec/builder/BuilderCodec$BuilderBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/builder/BuilderCodec$BuilderBase.java`

## Types

### class `BuilderBase`

```java
abstract class BuilderBase extends BuilderCodec.BuilderBase<T, S>> /* */
```

#### Fields

- `ExtraInfo> afterDecode`
- `int codecVersion`  
  _protected_
- `String documentation`  
  _protected_
- `?>>> entries`
- `?>> fields`
- `List<Metadata> metadata`  
  _protected_
- `int minCodecVersion`  
  _protected_
- `T> parentCodec`
- `StringTreeMap<BuilderCodec.KeyEntry<T>> stringTreeMap`  
  _final_
- `Supplier<T> supplier`  
  _final_
- `Class<T> tClass`  
  _final_
- `boolean useLegacyVersion`  
  _protected_
- `ValidationResults> validator`
- `boolean versioned`  
  _protected_

#### Methods / Constructors

- **ctor** `add(entry)`
- **ctor** `add(metadata)`
- **method** `S addField(@Nonnull KeyedCodec<FieldType> codec, @Nonnull BiConsumer<T, FieldType> setter, @Nonnull Function<T, FieldType> getter)`
- **method** `S addField(@Nonnull BuilderField<T, FieldType> entry)`
- **method** `S afterDecode(@Nonnull Consumer<T> afterDecode)`  
  _public_
- **method** `S afterDecode(BiConsumer<T, ExtraInfo> afterDecode)`  
  _public_
- **method** `S> append(KeyedCodec<FieldType> codec, @Nonnull BiConsumer<T, FieldType> setter, @Nonnull Function<T, FieldType> getter)`
- **method** `S> append(KeyedCodec<FieldType> codec, TriConsumer<T, FieldType, ExtraInfo> setter, BiFunction<T, ExtraInfo, FieldType> getter)`
- **method** `S> appendInherited(KeyedCodec<FieldType> codec, @Nonnull BiConsumer<T, FieldType> setter, @Nonnull Function<T, FieldType> getter, @Nonnull BiConsumer<T, T> inherit)`
- **method** `S> appendInherited(KeyedCodec<FieldType> codec, TriConsumer<T, FieldType, ExtraInfo> setter, BiFunction<T, ExtraInfo, FieldType> getter, TriConsumer<T, T, ExtraInfo> inherit)`
- **method** `BuilderCodec<T> build()`  
  _public_
- **method** `protected BuilderBase(Class<T> tClass, Supplier<T> supplier)`
- **method** `protected BuilderBase(Class<T> tClass, Supplier<T> supplier, @Nullable BuilderCodec<? super T> parentCodec)`
- **method** `S codecVersion(int minCodecVersion, int codecVersion)`  
  _public_
- **method** `S codecVersion(int codecVersion)`  
  _public_
- **method** `S documentation(String doc)`  
  _public_
- **ctor** `for(BuilderField<T, ?> field : fields)`
- **ctor** `if(parentCodec != null)`
- **method** `new IllegalArgumentException("Field already defined for this version range!")`
- **method** `S legacyVersioned()`  
  _public_
- **method** `S metadata(Metadata metadata)`  
  _public_
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `requireNonNull(afterDecode, "afterDecodeAndValidate can't be null!")`
- **ctor** `requireNonNull(afterDecode, "afterDecodeAndValidate can't be null!")`
- **ctor** `requireNonNull(validator, "validator can't be null!")`
- **method** `S self()`  
  _private_
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **method** `return self()`
- **ctor** `this(tClass, supplier, null)`
- **method** `S validator(BiConsumer<T, ValidationResults> validator)`  
  _public_
- **method** `S versioned()`  
  _public_

