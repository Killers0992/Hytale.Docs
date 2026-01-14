# server/core/modules/i18n/commands/GenerateI18nCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/i18n/commands/GenerateI18nCommand.java`

## Types

### class `GenerateI18nCommand`

```java
public class GenerateI18nCommand extends AbstractAsyncCommand
```

#### Fields

- `AssetPack baseAssetPack`
- `Path baseAssetPackRoot`
- `FlagArg cleanArg`  
  _final_
- `boolean cleanOldKeys`
- `CommandSender commandSender`
- `Set<T> difference`
- `return difference`
- `Properties diskAsProperties`
- `TranslationMap diskTranslationMap`
- `Set<String> extraneousDiskKeys`
- `String filename`
- `TranslationMap generatedMap`
- `String k`
- `HytaleLogger LOGGER`  
  _final_
- `String> map`
- `TranslationMap mergedMap`
- `TranslationMap mergedMap`
- `return mergedMap`
- `Path path`
- `throw throwable`
- `TranslationMap> translationFiles`
- `String v`
- `BufferedWriter writer`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `asMap()`
- **ctor** `booleanValue()`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `completedFuture(null)`
- **method** `Set<T> difference(@Nonnull Set<T> a, @Nonnull Set<T> b)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `forEnclosingClass()`
- **method** `public GenerateI18nCommand()`
- **ctor** `getBaseAssetPack()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getRoot()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `if(cleanOldKeys)`
- **ctor** `mergei18nWithOnDisk(path, generatedMap, cleanOldKeys)`
- **method** `TranslationMap mergei18nWithOnDisk(@Nonnull Path path, @Nonnull TranslationMap generated, boolean cleanOldKeys)`  
  _private_
- **ctor** `newBufferedWriter(path, new java.nio.file.OpenOption[0])`
- **method** `new Properties()`
- **ctor** `putAbsentKeys(diskTranslationMap)`
- **ctor** `putAbsentKeys(generated)`
- **ctor** `removeAll(b)`
- **ctor** `removeKeys(extraneousDiskKeys)`
- **ctor** `resolve(filename + ".lang")`
- **ctor** `sender()`
- **ctor** `sortByKeyBeforeFirstDot()`
- **ctor** `super("gen", "server.commands.i18n.gen.desc")`
- **method** `new TranslationMap()`
- **method** `new TranslationMap(diskAsProperties)`
- **ctor** `withFlagArg("clean", "server.commands.i18n.gen.clean.desc")`
- **ctor** `write(k)`
- **ctor** `write(" = ")`
- **ctor** `write(v)`
- **ctor** `writeTranslationMap(path, mergedMap)`
- **method** `void writeTranslationMap(@Nonnull Path path, @Nonnull TranslationMap translationMap)`  
  _private_

