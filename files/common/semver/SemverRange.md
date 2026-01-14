# common/semver/SemverRange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/semver/SemverRange.java`

## Types

### class `SemverRange`

```java
public class SemverRange implements SemverSatisfies
```

#### Fields

- `boolean and`  
  _final_
- `Codec<SemverRange> CODEC`  
  _final_
- `SemverSatisfies[] comparators`  
  _final_
- `SemverSatisfies[] comparators`
- `SemverSatisfies[] comparatorsAnd`
- `String[] comparatorStrings`
- `return false`
- `return false`
- `int i`
- `StringJoiner joiner`
- `String[] range`
- `Semver semver`
- `Semver semver`
- `Semver semver`
- `String[] split`
- `String subRange`
- `return true`
- `return true`
- `SemverRange WILDCARD`  
  _final_
- `return WILDCARD`
- `int y`

#### Methods / Constructors

- **ctor** `for(SemverSatisfies comparator : this.comparators)`
- **ctor** `for(SemverSatisfies comparator : this.comparators)`
- **ctor** `for(int i = 0; i < split.length; i++)`
- **ctor** `for(int y = 0; y < comparatorStrings.length; y++)`
- **method** `SemverRange fromString(String str)`  
  _static_
- **method** `return fromString(str, false)`
- **method** `SemverRange fromString(String str, boolean strict)`  
  _static_
- **ctor** `fromString(subRange)`
- **ctor** `fromString(comparatorStrings[i])`
- **ctor** `if(this.and)`
- **method** `new IllegalArgumentException("Range has an invalid number of arguments!")`
- **method** `new IllegalArgumentException("Invalid X-Range! " + subRange)`
- **ctor** `requireNonNull(str, "String can't be null!")`
- **method** `boolean satisfies(Semver semver)`  
  _public_
- **method** `new SemverRange(new SemverSatisfies[0], true)`
- **method** `public SemverRange(SemverSatisfies[] comparators, boolean and)`
- **method** `new SemverRange(comparatorsAnd, true)`
- **method** `new SemverRange(comparators, false)`
- **ctor** `split("\\|\\|")`
- **ctor** `split(" - ")`
- **ctor** `split(" ")`
- **method** `new StringJoiner(" || ")`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `trim()`
- **ctor** `trim()`

