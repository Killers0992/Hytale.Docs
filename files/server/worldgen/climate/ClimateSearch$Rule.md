# server/worldgen/climate/ClimateSearch$Rule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/ClimateSearch$Rule.java`

## Types

### class `Rule`

```java
public class Rule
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

