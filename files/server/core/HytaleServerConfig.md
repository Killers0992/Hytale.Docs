# server/core/HytaleServerConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/HytaleServerConfig.java`

## Types

### class `HytaleServerConfig`

```java
public class HytaleServerConfig
```

#### Fields

- `BsonDocument authCredentialStoreConfig`  
  _private_
- `AuthCredentialStoreProvider authCredentialStoreProvider`  
  _transient_
- `Duration authTimeout`  
  _private_
- `BuilderCodec<Module> BUILDER_CODEC`  
  _static_
- `BuilderCodec.Builder<Module> BUILDER_CODEC_BUILDER`  
  _static_
- `Integer burstCapacity`  
  _private_
- `BuilderCodec<HytaleServerConfig> CODEC`  
  _final_
- `DocumentContainingCodec<Module> CODEC`  
  _final_
- `BuilderCodec<Defaults> CODEC`  
  _final_
- `Codec<ConnectionTimeouts> CODEC`  
  _final_
- `Codec<RateLimitConfig> CODEC`  
  _final_
- `BuilderCodec<ModConfig> CODEC`  
  _final_
- `HytaleServerConfig config`
- `return config`
- `ConnectionTimeouts connectionTimeouts`  
  _private_
- `Duration DEFAULT_AUTH_TIMEOUT`  
  _final_
- `int DEFAULT_BURST_CAPACITY`  
  _final_
- `Duration DEFAULT_INITIAL_TIMEOUT`  
  _final_
- `int DEFAULT_MAX_VIEW_RADIUS`  
  _final_
- `int DEFAULT_PACKETS_PER_SECOND`  
  _final_
- `Duration DEFAULT_PLAY_TIMEOUT`  
  _final_
- `Defaults defaults`  
  _private_
- `boolean displayTmpTagsInStrings`  
  _private_
- `BsonDocument document`
- `BsonDocument document`  
  _private_
- `Boolean enabled`  
  _private_
- `Boolean enabled`  
  _private_
- `Boolean enabled`  
  _private_
- `GameMode gameMode`  
  _private_
- `KeyedCodec<GameMode> GAMEMODE`  
  _final_
- `AtomicBoolean hasChanged`  
  _transient_
- `HytaleServerConfig hytaleServerConfig`
- `return hytaleServerConfig`
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Duration initialTimeout`  
  _private_
- `Duration> joinTimeouts`
- `ModConfig> legacyPluginConfig`
- `boolean localCompressionEnabled`  
  _private_
- `Level> logLevels`
- `int maxPlayers`  
  _private_
- `int maxViewRadius`  
  _private_
- `ModConfig> modConfig`
- `Module> modules`
- `Module> modules`
- `String motd`  
  _private_
- `Integer packetsPerSecond`  
  _private_
- `String password`  
  _private_
- `Path PATH`  
  _final_
- `PlayerStorageProvider playerStorageProvider`  
  _private_
- `Duration playTimeout`  
  _private_
- `RateLimitConfig rateLimitConfig`  
  _private_
- `SemverRange requiredVersion`  
  _private_
- `String serverName`  
  _private_
- `Duration> unmodifiableJoinTimeouts`
- `Level> unmodifiableLogLevels`
- `Module> unmodifiableModules`
- `int VERSION`  
  _final_
- `String world`  
  _private_
- `KeyedCodec<String> WORLD`  
  _final_

#### Methods / Constructors

- **ctor** `asDocument()`
- **ctor** `asDocument()`
- **method** `new AtomicBoolean()`
- **method** `new BsonDocument()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **method** `new ConnectionTimeouts(this)`
- **method** `public ConnectionTimeouts(HytaleServerConfig hytaleServerConfig)`
- **method** `public ConnectionTimeouts()`
- **method** `boolean consumeHasChanged()`  
  _public_
- **method** `T decode(@Nonnull Codec<T> codec)`
- **method** `new Defaults(this)`
- **method** `private Defaults(HytaleServerConfig hytaleServerConfig)`
- **method** `private Defaults()`
- **ctor** `emptyMap()`
- **ctor** `encode(provider)`
- **method** `void encode(@Nonnull Codec<T> codec, @Nonnull T t)`
- **ctor** `get(this.document)`
- **ctor** `getAndSet(false)`
- **method** `AuthCredentialStoreProvider getAuthCredentialStoreProvider()`  
  _public_
- **method** `Duration getAuthTimeout()`  
  _public_
- **method** `int getBurstCapacity()`  
  _public_
- **method** `ConnectionTimeouts getConnectionTimeouts()`  
  _public_
- **method** `Optional<T> getData(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getDataNow(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getDataOrNull(@Nonnull KeyedCodec<T> keyedCodec)`
- **ctor** `getDefault()`
- **ctor** `getDefault()`
- **method** `Defaults getDefaults()`  
  _public_
- **method** `BsonDocument getDocument()`  
  _public_
- **method** `Boolean getEnabled()`  
  _public_
- **method** `Boolean getEnabled()`  
  _public_
- **method** `GameMode getGameMode()`  
  _public_
- **method** `Duration getInitialTimeout()`  
  _public_
- **method** `Duration> getJoinTimeouts()`
- **method** `Level> getLogLevels()`
- **method** `int getMaxPlayers()`  
  _public_
- **method** `int getMaxViewRadius()`  
  _public_
- **method** `ModConfig> getModConfig()`
- **method** `Module getModule(String moduleName)`  
  _public_
- **method** `Module getModule(@Nonnull String moduleName)`  
  _public_
- **method** `Module> getModules()`
- **method** `Module> getModules()`
- **method** `String getMotd()`  
  _public_
- **ctor** `getNow(this.document)`
- **ctor** `getOrNull(this.document)`
- **method** `int getPacketsPerSecond()`  
  _public_
- **method** `String getPassword()`  
  _public_
- **method** `PlayerStorageProvider getPlayerStorageProvider()`  
  _public_
- **method** `Duration getPlayTimeout()`  
  _public_
- **method** `RateLimitConfig getRateLimitConfig()`  
  _public_
- **method** `SemverRange getRequiredVersion()`  
  _public_
- **method** `String getServerName()`  
  _public_
- **method** `String getWorld()`  
  _public_
- **method** `new HytaleServerConfig()`
- **ctor** `if(this.authCredentialStoreProvider != null)`
- **ctor** `if(this.authCredentialStoreConfig != null)`
- **ctor** `if(config == null)`
- **method** `boolean isDisplayTmpTagsInStrings()`  
  _public_
- **method** `boolean isEnabled(boolean def)`  
  _public_
- **method** `boolean isEnabled()`  
  _public_
- **method** `boolean isLocalCompressionEnabled()`  
  _public_
- **ctor** `join()`
- **method** `HytaleServerConfig load()`  
  _static_
- **method** `return load(PATH)`
- **method** `HytaleServerConfig load(@Nonnull Path path)`  
  _static_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `void markChanged()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `private Module(@Nonnull HytaleServerConfig hytaleServerConfig)`
- **method** `private Module()`
- **ctor** `of("config.json", new String[0])`
- **ctor** `of(10L, ChronoUnit.SECONDS)`
- **ctor** `of(30L, ChronoUnit.SECONDS)`
- **ctor** `of(1L, ChronoUnit.MINUTES)`
- **method** `void put(@Nonnull KeyedCodec<T> keyedCodec, T t)`
- **ctor** `put(this.document, t)`
- **method** `new RateLimitConfig(this)`
- **method** `public RateLimitConfig()`
- **method** `public RateLimitConfig(HytaleServerConfig hytaleServerConfig)`
- **ctor** `remove(module)`
- **method** `void removeModule(@Nonnull String module)`  
  _public_
- **method** `new RuntimeException("Failed to read server config!", e)`
- **method** `CompletableFuture<Void> save(@Nonnull HytaleServerConfig hytaleServerConfig)`  
  _static_
- **method** `return save(PATH, hytaleServerConfig)`
- **method** `CompletableFuture<Void> save(@Nonnull Path path, @Nonnull HytaleServerConfig hytaleServerConfig)`  
  _static_
- **ctor** `set(true)`
- **method** `void setAuthCredentialStoreProvider(@Nonnull AuthCredentialStoreProvider provider)`  
  _public_
- **method** `void setAuthTimeout(Duration authTimeout)`  
  _public_
- **method** `void setBoot(HytaleServerConfig serverConfig, PluginIdentifier identifier, boolean enabled)`  
  _static_
- **method** `void setBurstCapacity(int burstCapacity)`  
  _public_
- **method** `void setConnectionTimeouts(@Nonnull ConnectionTimeouts connectionTimeouts)`  
  _public_
- **method** `void setDefaults(@Nonnull Defaults defaults)`  
  _public_
- **method** `void setDisplayTmpTagsInStrings(boolean displayTmpTagsInStrings)`  
  _public_
- **method** `void setDocument(@Nonnull BsonDocument document)`  
  _public_
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `void setEnabled(Boolean enabled)`  
  _public_
- **method** `void setGameMode(GameMode gameMode)`  
  _public_
- **method** `void setHytaleServerConfig(@Nonnull HytaleServerConfig hytaleServerConfig)`
- **method** `void setInitialTimeout(Duration initialTimeout)`  
  _public_
- **method** `void setJoinTimeouts(Map<String, Duration> joinTimeouts)`  
  _public_
- **method** `void setLocalCompressionEnabled(boolean localCompression)`  
  _public_
- **method** `void setLogLevels(@Nonnull Map<String, Level> logLevels)`  
  _public_
- **method** `void setMaxPlayers(int maxPlayers)`  
  _public_
- **method** `void setMaxViewRadius(int maxViewRadius)`  
  _public_
- **method** `void setModConfig(@Nonnull Map<PluginIdentifier, ModConfig> modConfig)`  
  _public_
- **method** `void setModules(@Nonnull Map<String, Module> modules)`  
  _public_
- **method** `void setModules(@Nonnull Map<String, Module> modules)`  
  _public_
- **method** `void setMotd(@Nonnull String motd)`  
  _public_
- **method** `void setPacketsPerSecond(int packetsPerSecond)`  
  _public_
- **method** `void setPassword(@Nonnull String password)`  
  _public_
- **method** `void setPlayerStorageProvider(@Nonnull PlayerStorageProvider playerStorageProvider)`  
  _public_
- **method** `void setPlayTimeout(Duration playTimeout)`  
  _public_
- **method** `void setRateLimitConfig(@Nonnull RateLimitConfig rateLimitConfig)`  
  _public_
- **method** `void setRequiredVersion(SemverRange requiredVersion)`  
  _public_
- **method** `void setServerName(@Nonnull String serverName)`  
  _public_
- **method** `void setWorld(String world)`  
  _public_
- **ctor** `unmodifiableMap(m)`
- **ctor** `unmodifiableMap(o.logLevels)`
- **ctor** `unmodifiableMap(this.modules)`
- **ctor** `unmodifiableMap(this.logLevels)`
- **ctor** `unmodifiableMap(this.modules)`
- **ctor** `unmodifiableMap(this.joinTimeouts)`
- **ctor** `valueOf(enabled)`
- **ctor** `valueOf(enabled)`
- **ctor** `valueOf(packetsPerSecond)`
- **ctor** `valueOf(burstCapacity)`
- **ctor** `valueOf(enabled)`
- **ctor** `writeDocument(path, document)`

### class `Module`

```java
static class Module
```

#### Fields

- `BuilderCodec<Module> BUILDER_CODEC`  
  _static_
- `BuilderCodec.Builder<Module> BUILDER_CODEC_BUILDER`  
  _static_
- `DocumentContainingCodec<Module> CODEC`  
  _final_
- `BsonDocument document`  
  _private_
- `Boolean enabled`  
  _private_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Module> modules`

#### Methods / Constructors

- **ctor** `asDocument()`
- **method** `new BsonDocument()`
- **ctor** `build()`
- **method** `T decode(@Nonnull Codec<T> codec)`
- **method** `void encode(@Nonnull Codec<T> codec, @Nonnull T t)`
- **ctor** `get(this.document)`
- **method** `Optional<T> getData(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getDataNow(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `T getDataOrNull(@Nonnull KeyedCodec<T> keyedCodec)`
- **method** `BsonDocument getDocument()`  
  _public_
- **method** `Boolean getEnabled()`  
  _public_
- **method** `Module getModule(@Nonnull String moduleName)`  
  _public_
- **method** `Module> getModules()`
- **ctor** `getNow(this.document)`
- **ctor** `getOrNull(this.document)`
- **method** `boolean isEnabled(boolean def)`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `private Module(@Nonnull HytaleServerConfig hytaleServerConfig)`
- **method** `private Module()`
- **method** `void put(@Nonnull KeyedCodec<T> keyedCodec, T t)`
- **ctor** `put(this.document, t)`
- **method** `void setDocument(@Nonnull BsonDocument document)`  
  _public_
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `void setHytaleServerConfig(@Nonnull HytaleServerConfig hytaleServerConfig)`
- **method** `void setModules(@Nonnull Map<String, Module> modules)`  
  _public_
- **ctor** `unmodifiableMap(this.modules)`
- **ctor** `valueOf(enabled)`

### class `Defaults`

```java
static class Defaults
```

#### Fields

- `BuilderCodec<Defaults> CODEC`  
  _final_
- `GameMode gameMode`  
  _private_
- `KeyedCodec<GameMode> GAMEMODE`  
  _final_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `String world`  
  _private_
- `KeyedCodec<String> WORLD`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `private Defaults(HytaleServerConfig hytaleServerConfig)`
- **method** `private Defaults()`
- **method** `GameMode getGameMode()`  
  _public_
- **method** `String getWorld()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `void setGameMode(GameMode gameMode)`  
  _public_
- **method** `void setWorld(String world)`  
  _public_

### class `ConnectionTimeouts`

```java
static class ConnectionTimeouts
```

#### Fields

- `Duration authTimeout`  
  _private_
- `Codec<ConnectionTimeouts> CODEC`  
  _final_
- `Duration DEFAULT_AUTH_TIMEOUT`  
  _final_
- `Duration DEFAULT_INITIAL_TIMEOUT`  
  _final_
- `Duration DEFAULT_PLAY_TIMEOUT`  
  _final_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Duration initialTimeout`  
  _private_
- `Duration> joinTimeouts`
- `Duration playTimeout`  
  _private_
- `Duration> unmodifiableJoinTimeouts`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public ConnectionTimeouts(HytaleServerConfig hytaleServerConfig)`
- **method** `public ConnectionTimeouts()`
- **method** `Duration getAuthTimeout()`  
  _public_
- **method** `Duration getInitialTimeout()`  
  _public_
- **method** `Duration> getJoinTimeouts()`
- **method** `Duration getPlayTimeout()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `of(10L, ChronoUnit.SECONDS)`
- **ctor** `of(30L, ChronoUnit.SECONDS)`
- **ctor** `of(1L, ChronoUnit.MINUTES)`
- **method** `void setAuthTimeout(Duration authTimeout)`  
  _public_
- **method** `void setInitialTimeout(Duration initialTimeout)`  
  _public_
- **method** `void setJoinTimeouts(Map<String, Duration> joinTimeouts)`  
  _public_
- **method** `void setPlayTimeout(Duration playTimeout)`  
  _public_
- **ctor** `unmodifiableMap(this.joinTimeouts)`

### class `RateLimitConfig`

```java
static class RateLimitConfig
```

#### Fields

- `Integer burstCapacity`  
  _private_
- `Codec<RateLimitConfig> CODEC`  
  _final_
- `int DEFAULT_BURST_CAPACITY`  
  _final_
- `int DEFAULT_PACKETS_PER_SECOND`  
  _final_
- `Boolean enabled`  
  _private_
- `HytaleServerConfig hytaleServerConfig`  
  _transient_
- `Integer packetsPerSecond`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getBurstCapacity()`  
  _public_
- **method** `int getPacketsPerSecond()`  
  _public_
- **method** `boolean isEnabled()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `public RateLimitConfig()`
- **method** `public RateLimitConfig(HytaleServerConfig hytaleServerConfig)`
- **method** `void setBurstCapacity(int burstCapacity)`  
  _public_
- **method** `void setEnabled(boolean enabled)`  
  _public_
- **method** `void setPacketsPerSecond(int packetsPerSecond)`  
  _public_
- **ctor** `valueOf(enabled)`
- **ctor** `valueOf(packetsPerSecond)`
- **ctor** `valueOf(burstCapacity)`

### class `ModConfig`

```java
static class ModConfig
```

#### Fields

- `BuilderCodec<ModConfig> CODEC`  
  _final_
- `Boolean enabled`  
  _private_
- `SemverRange requiredVersion`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Boolean getEnabled()`  
  _public_
- **method** `SemverRange getRequiredVersion()`  
  _public_
- **method** `void setBoot(HytaleServerConfig serverConfig, PluginIdentifier identifier, boolean enabled)`  
  _static_
- **method** `void setEnabled(Boolean enabled)`  
  _public_
- **method** `void setRequiredVersion(SemverRange requiredVersion)`  
  _public_
- **ctor** `valueOf(enabled)`

