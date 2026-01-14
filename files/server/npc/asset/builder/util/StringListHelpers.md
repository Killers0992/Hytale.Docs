# server/npc/asset/builder/util/StringListHelpers.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/util/StringListHelpers.java`

## Types

### class `StringListHelpers`

```java
public class StringListHelpers
```

#### Fields

- `List<String> list`
- `Pattern listListSplitter`  
  _static_
- `Pattern listSplitter`  
  _static_
- `Collection<String> r`
- `return r`

#### Methods / Constructors

- **ctor** `compile("[,; \t]")`
- **ctor** `compile("\\|")`
- **ctor** `emptyList()`
- **ctor** `emptySet()`
- **ctor** `emptySet()`
- **ctor** `forEachOrdered(result::add)`
- **ctor** `forEachOrdered(result::add)`
- **ctor** `identity()`
- **ctor** `identity()`
- **ctor** `map(s -> { Collection<String> r = supplier.get()`
- **ctor** `requireNonNull(result)`
- **ctor** `requireNonNull(result)`
- **method** `List<String> splitToStringList(String string, @Nullable Function<String, String> mapper)`  
  _static_
- **method** `void splitToStringList(String string, @Nullable Function<String, String> mapper, @Nonnull Collection<String> result)`  
  _static_
- **ctor** `splitToStringList(s, mapper, r)`
- **ctor** `splitToStringList(input, null)`
- **method** `List<List<String>> splitToStringListList(@Nullable String string, Function<String, String> mapper)`  
  _static_
- **method** `void splitToStringListList(String string, Function<String, String> mapper, @Nonnull Collection<Collection<String>> result, @Nonnull Supplier<Collection<String>> supplier)`  
  _static_
- **method** `Set<String> splitToStringSet(@Nullable String input)`  
  _static_
- **method** `Set<T> splitToStringSet(@Nullable String input, Function<String, T> transform)`
- **method** `String stringListListToString(@Nonnull Collection<Collection<String>> list)`  
  _static_
- **method** `List<Set<String>> stringListListToStringSetList(@Nonnull List<List<String>> group)`  
  _static_
- **method** `String stringListToString(@Nullable Collection<String> list)`  
  _static_
- **method** `Set<String> stringListToStringSet(@Nonnull List<String> list)`  
  _static_

