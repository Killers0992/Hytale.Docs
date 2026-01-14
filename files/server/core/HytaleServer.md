# server/core/HytaleServer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/HytaleServer.java`

## Types

### class `HytaleServer`

```java
public class HytaleServer
```

#### Fields

- `Semaphore aliveLock`  
  _final_
- `float atan2`
- `ServerAuthManager authManager`
- `Instant boot`  
  _final_
- `List<String> bootCommands`
- `AtomicBoolean booted`  
  _final_
- `AtomicBoolean booting`  
  _final_
- `long bootStart`  
  _final_
- `String border`
- `CommandManager commandManager`  
  _final_
- `Contexts contexts`
- `int DEFAULT_PORT`  
  _final_
- `return event`
- `EventBus eventBus`  
  _final_
- `UUID hardwareUUID`
- `HytaleServerConfig hytaleServerConfig`  
  _final_
- `HytaleServer instance`  
  _static_
- `return instance`
- `String join`
- `LoadAssetEvent loadAssetEvent`
- `HytaleLogger LOGGER`  
  _final_
- `PluginManifest manifest`
- `MetricsRegistry<HytaleServer> METRICS_REGISTRY`  
  _final_
- `return null`
- `ObjectArrayList<String> objectArrayList`
- `SentryOptions options`
- `OptionSet optionSet`
- `Object> pluginInfo`
- `PluginManager pluginManager`  
  _final_
- `List<PluginBase> plugins`
- `Object> pluginsContext`
- `int pluginsProgress`  
  _private_
- `double progress`
- `ShutdownReason reason`
- `List<String> reasons`
- `ScheduledExecutorService SCHEDULED_EXECUTOR`  
  _final_
- `Object> serverContext`
- `ServerManager serverManager`
- `AtomicReference<ShutdownReason> shutdown`  
  _final_
- `Thread shutdownHook`
- `Thread shutdownThread`
- `float sin`
- `Throwable t`
- `Throwable throwable`
- `Universe universe`
- `Universe universe`
- `Object> universeContext`

#### Methods / Constructors

- **ctor** `add("Singleplayer")`
- **ctor** `add("Multiplayer")`
- **ctor** `add("Fresh Universe")`
- **ctor** `addShutdownHook(shutdownHook)`
- **ctor** `atan2(0.0F, 0.0F)`
- **method** `new AtomicBoolean(false)`
- **method** `new AtomicBoolean(false)`
- **ctor** `boot()`
- **method** `void boot()`  
  _private_
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Throwable t)`
- **method** `new CommandManager()`
- **ctor** `configureScope(scope -> { /* */ UUID hardwareUUID = HardwareUtil.getUUID()`
- **ctor** `createKeepAliveThread(this.aliveLock)`
- **ctor** `dispatch(BootEvent.class)`
- **ctor** `dispatch(ShutdownEvent.class)`
- **method** `void doneSetup(PluginBase plugin)`  
  _public_
- **method** `void doneStart(PluginBase plugin)`  
  _public_
- **method** `void doneStop(PluginBase plugin)`  
  _public_
- **ctor** `ensureAvailability()`
- **ctor** `for(PluginManifest manifest : Constants.CORE_PLUGINS)`
- **ctor** `forceTimeHighResolution()`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **method** `HytaleServer get()`  
  _static_
- **method** `Instant getBoot()`  
  _public_
- **method** `long getBootStart()`  
  _public_
- **method** `CommandManager getCommandManager()`  
  _public_
- **method** `HytaleServerConfig getConfig()`  
  _public_
- **ctor** `getContexts()`
- **method** `EventBus getEventBus()`  
  _public_
- **ctor** `getInstance()`
- **ctor** `getManifest()`
- **ctor** `getOptionSet()`
- **method** `PluginManager getPluginManager()`  
  _public_
- **ctor** `getPlugins()`
- **ctor** `getReasons()`
- **method** `String getServerName()`  
  _public_
- **ctor** `getServerName()`
- **method** `ShutdownReason getShutdownReason()`  
  _public_
- **ctor** `getThrowable()`
- **method** `public HytaleServer()`
- **ctor** `if(serverManager != null)`
- **ctor** `if(universe != null)`
- **ctor** `if(hardwareUUID != null)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(universe == null)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(Constants.FRESH_UNIVERSE)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **method** `else if(total < 10 || saved % total / 10 == 0)`
- **ctor** `init()`
- **ctor** `init(options)`
- **ctor** `init()`
- **ctor** `init()`
- **ctor** `initialize()`
- **ctor** `initializeCredentialStore()`
- **method** `boolean isBooted()`  
  _public_
- **method** `boolean isBooting()`  
  _public_
- **method** `boolean isShuttingDown()`  
  _public_
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `load()`
- **ctor** `log("Starting HytaleServer")`
- **ctor** `log("Loading config...")`
- **ctor** `log("Early plugins loaded!! Disabling Sentry!!")`
- **ctor** `log("Enabling Sentry")`
- **ctor** `log("Setup phase...")`
- **ctor** `log("Asset validation passed")`
- **ctor** `log("Starting plugin manager...")`
- **ctor** `log("Failed to boot HytaleServer!")`
- **ctor** `log("Failed to save server config!")`
- **ctor** `log("Getting Hytale Universe ready...")`
- **ctor** `log("Universe ready!")`
- **ctor** `log("\033[0;32m===============================================================================================")`
- **ctor** `log("\033[0;32m===============================================================================================")`
- **ctor** `log("%sNo server tokens configured. Use /auth login to authenticate.", "\033[0;31m")`
- **ctor** `log("Shutdown triggered!!!")`
- **ctor** `log("Saving config...")`
- **ctor** `log("Shutdown completed!")`
- **ctor** `log("Exception while shutting down:")`
- **ctor** `log("Forcing shutdown!")`
- **ctor** `markGCHasRun()`
- **ctor** `nanoTime()`
- **ctor** `now()`
- **method** `new ObjectArrayList()`
- **method** `new PluginManager()`
- **ctor** `put("server", serverContext)`
- **ctor** `put("universe", universeContext)`
- **ctor** `put("plugins", pluginsContext)`
- **ctor** `rawLog(message)`
- **ctor** `rawLog("-=|" + message + "|0")`
- **ctor** `register("ShutdownReason", server -> { ShutdownReason reason = server.shutdown.get()`
- **ctor** `register("JVM", JVMMetrics.METRICS_REGISTRY)`
- **ctor** `register(info -> { /* */ Universe universe = Universe.get()`
- **ctor** `registerCommands()`
- **ctor** `registerCorePlugin(manifest)`
- **ctor** `release()`
- **ctor** `reloadLogLevels()`
- **method** `void reportSaveProgress(@Nonnull World world, int saved, int total)`  
  _public_
- **method** `void reportSingleplayerStatus(String message)`  
  _public_
- **ctor** `requireNonNull(reason, "Server shutdown reason can't be null!")`
- **ctor** `resetFinally()`
- **method** `new Semaphore(0)`
- **ctor** `sendSingleplayerProgress()`
- **ctor** `sendSingleplayerProgress()`
- **ctor** `sendSingleplayerProgress()`
- **ctor** `sendSingleplayerProgress()`
- **ctor** `sendSingleplayerProgress()`
- **method** `void sendSingleplayerProgress()`  
  _public_
- **ctor** `sendSingleplayerSignal("-=|Enabled|0")`
- **ctor** `sendSingleplayerSignal(">> Singleplayer Ready <<")`
- **method** `void sendSingleplayerSignal(String message)`  
  _private_
- **method** `new SentryOptions()`
- **ctor** `set(true)`
- **ctor** `setDaemon(false)`
- **ctor** `setDaemon(false)`
- **ctor** `setDsn("https://6043a13c7b5c45b5c834b6d896fb378e@sentry.hytale.com/4")`
- **ctor** `setEnvironment("release")`
- **ctor** `setIndent(25)`
- **ctor** `setup()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown()`
- **ctor** `shutdown0(ShutdownReason.SIGINT)`
- **method** `void shutdown0(@Nonnull ShutdownReason reason)`
- **ctor** `shutdownServer(ShutdownReason.SHUTDOWN)`
- **method** `void shutdownServer()`  
  _public_
- **ctor** `shutdownServer(ShutdownReason.SHUTDOWN)`
- **method** `void shutdownServer(@Nonnull ShutdownReason reason)`  
  _public_
- **ctor** `sin(0.0F)`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `valuesOf(Options.BOOT_COMMAND)`
- **ctor** `waitForBindComplete()`

