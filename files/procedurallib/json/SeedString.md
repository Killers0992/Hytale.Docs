# procedurallib/json/SeedString.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/SeedString.java`

## Types

### class `SeedString`

```java
public class SeedString extends SeedResource> /* */
```

#### Fields

- `String altOriginal`
- `String altSeed`
- `SeedResource DEFAULT_RESOURCE`  
  _final_
- `int hash`  
  _final_
- `String original`  
  _final_
- `String seed`  
  _final_
- `T t`  
  _final_

#### Methods / Constructors

- **method** `SeedString<T> alternateOriginal(String suffix)`  
  _public_
- **method** `SeedString<T> append(String suffix)`  
  _public_
- **method** `SeedString<T> appendToOriginal(String suffix)`  
  _public_
- **method** `T get()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `requireNonNull(t, "SeedResource must not be null. Use SeedString#DEFAULT")`
- **method** `public SeedString(String original, @Nonnull T t)`
- **method** `public SeedString(String original, String seed, @Nonnull T t)`
- **method** `new SeedString(this.original, this.seed + this.seed, this.t)`
- **method** `new SeedString(this.original, this.original + this.original, this.t)`
- **method** `new SeedString(altOriginal, altSeed, this.t)`
- **ctor** `this(original, original, t)`
- **method** `String toString()`  
  _public_

