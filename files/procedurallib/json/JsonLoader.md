# procedurallib/json/JsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/JsonLoader.java`

## Types

### class `JsonLoader`

```java
abstract class JsonLoader extends SeedResource, T> /* */ extends Loader<K, T> /* */
```

#### Fields

- `return defaultValue`
- `JsonElement element`
- `return element`
- `Path file`
- `JsonElement json`  
  _final_
- `char JSON_FILEPATH_SEPARATOR`  
  _final_
- `JsonElement jsonElement`
- `return jsonElement`
- `String KEY_FILE`  
  _final_
- `return null`
- `return null`
- `JsonObject object`
- `JsonReader reader`
- `throw throwable`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `apply(element)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable e)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `throw error("Missing property '%s'", new Object[] { key })`
- **method** `Error error(String format, Object... args)`  
  _static_
- **method** `Error error(Throwable parent, String format, Object... args)`  
  _static_
- **method** `JsonElement get(String name)`  
  _public_
- **ctor** `get(name)`
- **ctor** `get(name)`
- **ctor** `getAsJsonObject()`
- **method** `JsonElement getRaw(String name)`  
  _public_
- **method** `boolean has(String name)`  
  _public_
- **ctor** `if(element == null)`
- **ctor** `if(defaultValue != null)`
- **method** `boolean isBoolean(JsonElement element)`  
  _static_
- **method** `boolean isNumber(JsonElement element)`  
  _static_
- **method** `boolean isString(JsonElement element)`  
  _static_
- **method** `public JsonLoader(SeedString<K> seed, Path dataFolder, @Nullable JsonElement json)`
- **method** `JsonElement loadFile(@Nonnull String filePath)`  
  _protected_
- **method** `return loadFile(filePath)`
- **method** `return loadFile(filePath)`
- **method** `JsonElement loadFileConstructor(@Nonnull String filePath)`  
  _protected_
- **method** `JsonElement loadFileElem(@Nonnull String filePath)`  
  _protected_
- **method** `return mustGet(key, defaultValue, JsonObject.class, JsonElement::isJsonObject, JsonElement::getAsJsonObject)`
- **method** `return mustGet(key, defaultValue, JsonArray.class, JsonElement::isJsonArray, JsonElement::getAsJsonArray)`
- **method** `return mustGet(key, defaultValue, String.class, JsonLoader::isString, JsonElement::getAsString)`
- **method** `return mustGet(key, defaultValue, Boolean.class, JsonLoader::isBoolean, JsonElement::getAsBoolean)`
- **method** `return mustGet(key, defaultValue, Number.class, JsonLoader::isNumber, JsonElement::getAsNumber)`
- **method** `V mustGet(@Nonnull String key, @Nullable V defaultValue, @Nonnull Class<V> type, @Nonnull Predicate<JsonElement> predicate, @Nonnull Function<JsonElement, V> mapper)`
- **method** `V mustGet(@Nonnull String key, @Nullable JsonElement element, @Nullable V defaultValue, @Nonnull Class<V> type, @Nonnull Predicate<JsonElement> predicate, @Nonnull Function<JsonElement, V> mapper)`
- **method** `JsonArray mustGetArray(@Nonnull String key, @Nullable JsonArray defaultValue)`  
  _protected_
- **method** `Boolean mustGetBool(@Nonnull String key, @Nullable Boolean defaultValue)`  
  _protected_
- **method** `Number mustGetNumber(@Nonnull String key, @Nullable Number defaultValue)`  
  _protected_
- **method** `JsonObject mustGetObject(@Nonnull String key, @Nullable JsonObject defaultValue)`  
  _protected_
- **method** `String mustGetString(@Nonnull String key, @Nullable String defaultValue)`  
  _protected_
- **ctor** `parseReader(reader)`
- **ctor** `super(seed, dataFolder)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `char JSON_FILEPATH_SEPARATOR`  
  _final_
- `String KEY_FILE`  
  _final_

