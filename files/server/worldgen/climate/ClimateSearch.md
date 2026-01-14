# server/worldgen/climate/ClimateSearch.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/ClimateSearch.java`

## Types

### class `ClimateSearch`

```java
public class ClimateSearch
```

### class `Result`

```java
final class Result extends Record
```

#### Fields

- `ClimateSearch.Range continent`  
  _final_
- `Range DEFAULT`  
  _final_
- `double dif`
- `ClimateSearch.Range fade`  
  _final_
- `ClimateSearch.Range intensity`  
  _final_
- `Vector2i position`  
  _final_
- `double radius`  
  _final_
- `double score`  
  _final_
- `double score`
- `double sumScore`
- `double sumWeight`  
  _transient_
- `ClimateSearch.Range temperature`  
  _final_
- `long time_ms`  
  _final_
- `double value`  
  _final_
- `double weight`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `Vector2i position()`  
  _public_
- **method** `String pretty()`  
  _public_
- **method** `new Range(0.0D, 1.0D, 0.0D)`
- **method** `public Range(double value, double radius, double weight)`
- **method** `public Result(Vector2i position, double score, long time_ms)`
- **method** `public Rule(ClimateSearch.Range continent, ClimateSearch.Range temperature, ClimateSearch.Range intensity, ClimateSearch.Range fade)`
- **method** `double score()`  
  _public_
- **method** `double score(double continent, double temperature, double intensity, double fade)`  
  _public_
- **method** `double score(double value)`  
  _public_
- **method** `boolean test(double value)`  
  _public_
- **method** `long time_ms()`  
  _public_
- **method** `String toString()`  
  _final_

### class `Rule`

```java
static class Rule
```

#### Fields

- `ClimateSearch.Range continent`  
  _final_
- `ClimateSearch.Range fade`  
  _final_
- `ClimateSearch.Range intensity`  
  _final_
- `double sumScore`
- `double sumWeight`  
  _transient_
- `ClimateSearch.Range temperature`  
  _final_

#### Methods / Constructors

- **method** `public Rule(ClimateSearch.Range continent, ClimateSearch.Range temperature, ClimateSearch.Range intensity, ClimateSearch.Range fade)`
- **method** `double score(double continent, double temperature, double intensity, double fade)`  
  _public_

### class `Range`

```java
static class Range
```

#### Fields

- `Range DEFAULT`  
  _final_
- `double dif`
- `double radius`  
  _final_
- `double value`  
  _final_
- `double weight`  
  _final_

#### Methods / Constructors

- **method** `new Range(0.0D, 1.0D, 0.0D)`
- **method** `public Range(double value, double radius, double weight)`
- **method** `double score(double value)`  
  _public_
- **method** `boolean test(double value)`  
  _public_

