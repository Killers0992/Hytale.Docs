# server/core/ui/browser/FileBrowserConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/ui/browser/FileBrowserConfig.java`

## Types

### class `FileBrowserConfig`

```java
final class FileBrowserConfig extends Record
```

### class `RootEntry`

```java
final class RootEntry extends Record /* */
```

#### Fields

- `Set<String> allowedExtensions`  
  _private_
- `String currentPathId`  
  _private_
- `FileListProvider customProvider`  
  _private_
- `LocalizableString displayName`  
  _final_
- `boolean enableDirectoryNav`  
  _private_
- `boolean enableMultiSelect`  
  _private_
- `boolean enableRootSelector`  
  _private_
- `boolean enableSearch`  
  _private_
- `String listElementId`  
  _private_
- `int maxResults`  
  _private_
- `Path path`  
  _final_
- `List<FileBrowserConfig.RootEntry> roots`  
  _private_
- `String rootSelectorId`  
  _private_
- `String searchInputId`  
  _private_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **method** `Builder allowedExtensions(@Nonnull String... extensions)`  
  _public_
- **method** `Builder allowedExtensions(@Nonnull Set<String> extensions)`  
  _public_
- **method** `FileBrowserConfig build()`  
  _public_
- **method** `Builder builder()`  
  _static_
- **method** `new Builder()`
- **method** `Builder currentPathId(@Nullable String currentPathId)`  
  _public_
- **method** `Builder customProvider(@Nullable FileListProvider provider)`  
  _public_
- **method** `LocalizableString displayName()`  
  _public_
- **method** `Builder enableDirectoryNav(boolean enable)`  
  _public_
- **method** `Builder enableMultiSelect(boolean enable)`  
  _public_
- **method** `Builder enableRootSelector(boolean enable)`  
  _public_
- **method** `Builder enableSearch(boolean enable)`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `new FileBrowserConfig(this.listElementId, this.rootSelectorId, this.searchInputId, this.currentPathId, this.roots, this.allowedExtensions, this.enableRootSelector, this.enableSearch, this.enableDirectoryNav, this.enableMultiSelect, this.maxResults, this.customProvider)`
- **method** `int hashCode()`  
  _final_
- **method** `Builder listElementId(@Nonnull String listElementId)`  
  _public_
- **method** `Builder maxResults(int maxResults)`  
  _public_
- **ctor** `of()`
- **ctor** `of()`
- **method** `public RootEntry(@Nonnull LocalizableString displayName, @Nonnull Path path)`
- **method** `public RootEntry(@Nonnull String displayName, @Nonnull Path path)`
- **method** `Builder roots(@Nonnull List<FileBrowserConfig.RootEntry> roots)`  
  _public_
- **method** `Builder rootSelectorId(@Nullable String rootSelectorId)`  
  _public_
- **method** `Builder searchInputId(@Nullable String searchInputId)`  
  _public_
- **method** `String toString()`  
  _final_

### class `Builder`

```java
static class Builder
```

#### Fields

- `Set<String> allowedExtensions`  
  _private_
- `String currentPathId`  
  _private_
- `FileListProvider customProvider`  
  _private_
- `boolean enableDirectoryNav`  
  _private_
- `boolean enableMultiSelect`  
  _private_
- `boolean enableRootSelector`  
  _private_
- `boolean enableSearch`  
  _private_
- `String listElementId`  
  _private_
- `int maxResults`  
  _private_
- `List<FileBrowserConfig.RootEntry> roots`  
  _private_
- `String rootSelectorId`  
  _private_
- `String searchInputId`  
  _private_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **method** `Builder allowedExtensions(@Nonnull String... extensions)`  
  _public_
- **method** `Builder allowedExtensions(@Nonnull Set<String> extensions)`  
  _public_
- **method** `FileBrowserConfig build()`  
  _public_
- **method** `Builder currentPathId(@Nullable String currentPathId)`  
  _public_
- **method** `Builder customProvider(@Nullable FileListProvider provider)`  
  _public_
- **method** `Builder enableDirectoryNav(boolean enable)`  
  _public_
- **method** `Builder enableMultiSelect(boolean enable)`  
  _public_
- **method** `Builder enableRootSelector(boolean enable)`  
  _public_
- **method** `Builder enableSearch(boolean enable)`  
  _public_
- **method** `new FileBrowserConfig(this.listElementId, this.rootSelectorId, this.searchInputId, this.currentPathId, this.roots, this.allowedExtensions, this.enableRootSelector, this.enableSearch, this.enableDirectoryNav, this.enableMultiSelect, this.maxResults, this.customProvider)`
- **method** `Builder listElementId(@Nonnull String listElementId)`  
  _public_
- **method** `Builder maxResults(int maxResults)`  
  _public_
- **ctor** `of()`
- **ctor** `of()`
- **method** `Builder roots(@Nonnull List<FileBrowserConfig.RootEntry> roots)`  
  _public_
- **method** `Builder rootSelectorId(@Nullable String rootSelectorId)`  
  _public_
- **method** `Builder searchInputId(@Nullable String searchInputId)`  
  _public_

