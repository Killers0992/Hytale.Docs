# server/core/universe/world/chunk/ChunkColumn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/ChunkColumn.java`

## Types

### class `ChunkColumn`

```java
public class ChunkColumn implements Component<ChunkStore> /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `BuilderCodec<ChunkColumn> CODEC`  
  _final_
- `int i`
- `int i`
- `int i`
- `int j`
- `int j`
- `int length`
- `int length`
- `int length`
- `ChunkColumn newChunk`
- `return newChunk`
- `ChunkColumn newChunk`
- `return newChunk`
- `return null`
- `Ref<ChunkStore> section`
- `Ref<ChunkStore> section`
- `Ref<ChunkStore> section`
- `Holder<ChunkStore> sectionHolder`
- `Holder<ChunkStore> sectionHolder`
- `Holder<ChunkStore>[] sectionHolders`  
  _private_
- `Ref<ChunkStore>[] sections`  
  _final_
- `Store<ChunkStore> store`
- `Holder<ChunkStore>[] temp`
- `return temp`

#### Methods / Constructors

- **ctor** `arraycopy(chunk.sectionHolders, 0, arrayOfHolder, 0, chunk.sectionHolders.length)`
- **ctor** `build()`
- **method** `public ChunkColumn(Holder<ChunkStore>[] sectionHolders)`
- **method** `new ChunkColumn()`
- **method** `new ChunkColumn()`
- **method** `public ChunkColumn()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `Component<ChunkStore> cloneSerializable()`  
  _public_
- **ctor** `copyEntity(section)`
- **ctor** `copySerializableEntity(section)`
- **ctor** `copySerializableEntity(section)`
- **ctor** `for(int i = 0; i < chunk.sections.length; i++)`
- **ctor** `for(int j = 0; j < this.sectionHolders.length; j++)`
- **ctor** `for(int i = 0; i < this.sections.length; i++)`
- **ctor** `for(int j = 0; j < this.sectionHolders.length; j++)`
- **ctor** `for(int i = 0; i < this.sections.length; i++)`
- **ctor** `getChunkColumnComponentType()`
- **method** `ChunkColumn> getComponentType()`
- **method** `Ref<ChunkStore> getSection(int section)`  
  _public_
- **method** `Holder<ChunkStore>[] getSectionHolders()`  
  _public_
- **method** `Ref<ChunkStore>[] getSections()`  
  _public_
- **ctor** `getStore()`
- **ctor** `if(this.sectionHolders != null)`
- **ctor** `if(sectionHolder != null)`
- **ctor** `if(this.sectionHolders != null)`
- **ctor** `if(sectionHolder != null)`
- **ctor** `max(chunk.sectionHolders.length, chunk.sections.length)`
- **ctor** `max(this.sectionHolders.length, this.sections.length)`
- **ctor** `max(this.sectionHolders.length, this.sections.length)`
- **method** `void putSectionHolders(Holder<ChunkStore>[] holders)`  
  _public_
- **method** `Holder<ChunkStore>[] takeSectionHolders()`  
  _public_

