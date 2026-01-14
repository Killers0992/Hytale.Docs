# server/worldgen/zone/Zone.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zone/Zone.java`

## Types

### class `Zone`

```java
final class Zone extends Record /* */
```

### class `Unique`

```java
final class Unique extends Record
```

### class `UniqueEntry`

```java
final class UniqueEntry extends Record
```

### class `UniqueCandidate`

```java
final class UniqueCandidate extends Record
```

#### Fields

- `UniqueCandidate[] EMPTY_ARRAY`  
  _final_
- `Vector2i[] positions`  
  _final_
- `Zone.UniqueEntry zone`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `Vector2i[] positions()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `public UniqueCandidate(@Nonnull Zone.UniqueEntry zone, @Nonnull Vector2i[] positions)`
- **method** `Zone.UniqueEntry zone()`  
  _public_

