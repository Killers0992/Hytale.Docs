# server/core/plugin/pending/PendingLoadPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/pending/PendingLoadPlugin.java`

## Types

### class `PendingLoadPlugin`

```java
abstract class PendingLoadPlugin
```

#### Fields

- `HashSet<PluginIdentifier> classpathPlugins`
- `EntryNode dep`
- `boolean didWork`
- `Set<PluginIdentifier> edge`  
  _final_
- `EntryNode> entry`
- `return false`
- `return false`
- `return false`
- `PluginIdentifier identifier`  
  _final_
- `PluginIdentifier identifier`
- `EntryNode>> iterator`
- `ObjectArrayList<PendingLoadPlugin> loadOrder`
- `PluginManifest manifest`  
  _final_
- `PluginManifest manifest`
- `PluginManifest manifest`
- `Set<PluginIdentifier>> missingDependencies`
- `Set<PluginIdentifier>> missingLoadBefore`
- `EntryNode node`
- `EntryNode> nodes`
- `Path path`  
  _final_
- `PendingLoadPlugin plugin`  
  _final_
- `ObjectArrayList<PendingLoadPlugin> plugins`
- `int result`
- `return result`
- `StringBuilder sb`
- `StringBuilder sb`
- `List<PluginManifest> subPlugins`
- `EntryNode targetNode`
- `PendingLoadPlugin that`
- `return true`

#### Methods / Constructors

- **ctor** `add(depId)`
- **ctor** `add(depId)`
- **ctor** `add(identifier)`
- **ctor** `add(targetId)`
- **ctor** `add(node.plugin)`
- **ctor** `addAll(classpathPlugins)`
- **ctor** `append("Missing required dependencies:\n")`
- **ctor** `append("\n")`
- **ctor** `append("Missing loadBefore targets:\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **method** `List<PendingLoadPlugin> calculateLoadOrder(@Nonnull Map<PluginIdentifier, PendingLoadPlugin> pending)`  
  _static_
- **method** `PendingLoadPlugin createSubPendingLoadPlugin(PluginManifest paramPluginManifest)`  
  _abstract_
- **method** `List<PendingLoadPlugin> createSubPendingLoadPlugins()`  
  _public_
- **method** `boolean dependsOn(PluginIdentifier identifier)`  
  _public_
- **ctor** `emptyList()`
- **method** `private EntryNode(PendingLoadPlugin plugin)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.path, that.path)`
- **ctor** `for(PluginManifest subManifest : subPlugins)`
- **ctor** `get(identifier)`
- **ctor** `get(targetId)`
- **method** `PluginIdentifier getIdentifier()`  
  _public_
- **ctor** `getKey()`
- **method** `PluginManifest getManifest()`  
  _public_
- **method** `Path getPath()`  
  _public_
- **ctor** `getSubPlugins()`
- **ctor** `getValue()`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hasNext()`
- **ctor** `if(targetNode != null)`
- **ctor** `if(!didWork)`
- **ctor** `inherit(this.manifest)`
- **method** `boolean isInServerClassPath()`  
  _abstract_
- **ctor** `iterator()`
- **method** `PluginBase load()`  
  _abstract_
- **ctor** `next()`
- **ctor** `PendingLoadPlugin(@Nullable Path path, @Nonnull PluginManifest manifest)`
- **method** `new PluginIdentifier(manifest)`
- **ctor** `remove()`
- **ctor** `remove(identifier)`
- **method** `new StringBuilder()`
- **method** `new StringBuilder("Found cyclic dependency between plugins:\n")`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `EntryNode`

```java
final class EntryNode
```

#### Fields

- `Set<PluginIdentifier> edge`  
  _final_
- `PendingLoadPlugin plugin`  
  _final_

#### Methods / Constructors

- **method** `private EntryNode(PendingLoadPlugin plugin)`
- **method** `String toString()`  
  _public_

