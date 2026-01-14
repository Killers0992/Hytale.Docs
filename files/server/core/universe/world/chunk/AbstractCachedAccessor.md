# server/core/universe/world/chunk/AbstractCachedAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/AbstractCachedAccessor.java`

## Types

### class `AbstractCachedAccessor`

```java
abstract class AbstractCachedAccessor
```

#### Fields

- `Ref<ChunkStore> chunk`
- `return chunk`
- `Ref<ChunkStore>[] chunks`  
  _private_
- `ComponentAccessor<ChunkStore> commandBuffer`  
  _protected_
- `Component<ChunkStore> component`
- `int i`
- `int index`
- `int index`
- `int index`
- `int index3d`
- `int index3d`
- `int length`  
  _private_
- `int minX`  
  _private_
- `int minY`  
  _private_
- `int minZ`  
  _private_
- `return null`
- `return null`
- `return null`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> section`
- `return section`
- `Ref<ChunkStore> section`
- `Component<ChunkStore>[][] sectionComponents`  
  _private_
- `Component<ChunkStore>[] sectionComps`
- `Ref<ChunkStore>[] sections`  
  _private_
- `int size2d`
- `int size3d`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `protected AbstractCachedAccessor(int numComponents)`
- **ctor** `for(int i = 0; i < this.sectionComponents.length; i++)`
- **method** `Ref<ChunkStore> getChunk(int cx, int cz)`  
  _public_
- **ctor** `getChunkSectionReference(this.commandBuffer, cx, cy, cz)`
- **ctor** `getChunkSectionReference(this.commandBuffer, cx, cy, cz)`
- **ctor** `getComponent(ref, componentType)`
- **ctor** `getComponent(section, componentType)`
- **method** `T getComponentSection(int cx, int cy, int cz, int typeIndex, @Nonnull ComponentType<ChunkStore, T> componentType)`
- **method** `Ref<ChunkStore> getSection(int cx, int cy, int cz)`  
  _public_
- **ctor** `getSection(cx, cy, cz)`
- **ctor** `getSection(cx, cy, cz)`
- **ctor** `if(this.chunks == null || this.chunks.length < size2d)`
- **ctor** `if(sectionComps == null || sectionComps.length < size3d)`
- **ctor** `if(this.sections == null || this.sections.length < size3d)`
- **ctor** `if(index3d >= 0 && index3d < this.sections.length)`
- **ctor** `if(index >= 0 && index < this.chunks.length)`
- **ctor** `if(chunk == null)`
- **ctor** `if(index >= 0 && index < this.sections.length)`
- **ctor** `if(section == null)`
- **ctor** `if(index >= 0 && index < this.sections.length)`
- **ctor** `if(component == null)`
- **method** `void init(ComponentAccessor<ChunkStore> commandBuffer, int cx, int cy, int cz, int radius)`  
  _protected_
- **method** `void insertSection(Ref<ChunkStore> section, int cx, int cy, int cz)`  
  _protected_
- **method** `void insertSectionComponent(int index, Component<ChunkStore> component, int cx, int cy, int cz)`  
  _protected_

