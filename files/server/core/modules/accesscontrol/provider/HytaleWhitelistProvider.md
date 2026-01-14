# server/core/modules/accesscontrol/provider/HytaleWhitelistProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/provider/HytaleWhitelistProvider.java`

## Types

### class `HytaleWhitelistProvider`

```java
public class HytaleWhitelistProvider extends BlockingDiskFile implements AccessProvider
```

#### Fields

- `JsonElement element`
- `boolean isEnabled`  
  _private_
- `JsonArray jsonArray`
- `JsonObject jsonObject`
- `JsonObject jsonObject`
- `JsonWriter jsonWriter`
- `ReadWriteLock lock`  
  _final_
- `boolean result`
- `return result`
- `throw throwable`
- `Set<UUID> whitelist`  
  _final_

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `booleanValue()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void create(@Nonnull BufferedWriter fileWriter)`  
  _protected_
- **ctor** `endObject()`
- **ctor** `for(UUID uuid : this.whitelist)`
- **ctor** `getAsBoolean()`
- **method** `CompletableFuture<Optional<String>> getDisconnectReason(UUID uuid)`  
  _public_
- **method** `Set<UUID> getList()`  
  _public_
- **method** `public HytaleWhitelistProvider()`
- **ctor** `if(element instanceof JsonObject)`
- **ctor** `if(result)`
- **method** `boolean isEnabled()`  
  _public_
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonParseException("element is not JsonObject!")`
- **method** `new JsonWriter(fileWriter)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `boolean modify(@Nonnull Function<Set<UUID>, Boolean> consumer)`  
  _public_
- **ctor** `parseReader(fileReader)`
- **method** `void read(@Nonnull BufferedReader fileReader)`  
  _protected_
- **method** `new ReentrantReadWriteLock()`
- **method** `void setEnabled(boolean isEnabled)`  
  _public_
- **ctor** `syncSave()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unmodifiableSet(this.whitelist)`
- **method** `void write(@Nonnull BufferedWriter fileWriter)`  
  _protected_

