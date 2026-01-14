# server/core/ui/browser/FileListProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/ui/browser/FileListProvider.java`

## Types

### interface `FileListProvider`

```java
public interface FileListProvider
```

#### Fields

- `String displayName`  
  _final_
- `boolean isDirectory`  
  _final_
- `int matchScore`  
  _final_
- `String name`  
  _final_

#### Methods / Constructors

- **method** `String displayName()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `public FileEntry(@Nonnull String name, @Nonnull String displayName, boolean isDirectory, int matchScore)`
- **method** `public FileEntry(@Nonnull String name, boolean isDirectory)`
- **method** `public FileEntry(@Nonnull String name, @Nonnull String displayName, boolean isDirectory)`
- **method** `List<FileEntry> getFiles(@Nonnull Path paramPath, @Nonnull String paramString)`
- **method** `int hashCode()`  
  _final_
- **method** `boolean isDirectory()`  
  _public_
- **method** `int matchScore()`  
  _public_
- **method** `String name()`  
  _public_
- **ctor** `this(name, name, isDirectory, 0)`
- **ctor** `this(name, displayName, isDirectory, 0)`
- **method** `String toString()`  
  _final_

### class `FileEntry`

```java
final class FileEntry extends Record
```

#### Fields

- `String displayName`  
  _final_
- `boolean isDirectory`  
  _final_
- `int matchScore`  
  _final_
- `String name`  
  _final_

#### Methods / Constructors

- **method** `String displayName()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `public FileEntry(@Nonnull String name, @Nonnull String displayName, boolean isDirectory, int matchScore)`
- **method** `public FileEntry(@Nonnull String name, boolean isDirectory)`
- **method** `public FileEntry(@Nonnull String name, @Nonnull String displayName, boolean isDirectory)`
- **method** `int hashCode()`  
  _final_
- **method** `boolean isDirectory()`  
  _public_
- **method** `int matchScore()`  
  _public_
- **method** `String name()`  
  _public_
- **ctor** `this(name, name, isDirectory, 0)`
- **ctor** `this(name, displayName, isDirectory, 0)`
- **method** `String toString()`  
  _final_

