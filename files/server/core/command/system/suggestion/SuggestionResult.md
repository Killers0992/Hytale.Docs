# server/core/command/system/suggestion/SuggestionResult.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/suggestion/SuggestionResult.java`

## Types

### class `SuggestionResult`

```java
public class SuggestionResult
```

#### Fields

- `int FUZZY_SUGGESTION_MAX_RESULTS`  
  _final_
- `int fuzzyValue`
- `Comparator<IntObjectPair<String>> INTEGER_STRING_PAIR_COMPARATOR`  
  _final_
- `int lowestStoredFuzzyValue`
- `ObjectArrayList<IntObjectPair> objectArrayList`
- `List<String> suggestions`  
  _final_
- `return this`
- `return this`
- `String toString`

#### Methods / Constructors

- **ctor** `add(suggestion)`
- **ctor** `apply(item)`
- **ctor** `comparingInt(IntObjectPair::leftInt)`
- **ctor** `for(DataType item : items)`
- **ctor** `for(IntObjectPair<String> integerStringPair : objectArrayList)`
- **method** `SuggestionResult fuzzySuggest(@Nonnull String input, @Nonnull Collection<DataType> items, @Nonnull Function<DataType, String> toStringFunction)`
- **ctor** `getFuzzyDistance(toString, input, Locale.ENGLISH)`
- **method** `List<String> getSuggestions()`  
  _public_
- **ctor** `if(fuzzyValue < lowestStoredFuzzyValue)`
- **ctor** `leftInt()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList(5)`
- **method** `SuggestionResult suggest(@Nonnull String suggestion)`  
  _public_
- **method** `SuggestionResult suggest(@Nonnull Function<DataType, String> toStringFunction, @Nonnull DataType suggestion)`
- **method** `SuggestionResult suggest(@Nonnull Object objectToString)`  
  _public_

