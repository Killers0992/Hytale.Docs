# server/core/modules/entity/component/SnapshotBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/component/SnapshotBuffer.java`

## Types

### class `SnapshotBuffer`

```java
public class SnapshotBuffer implements Component<EntityStore> /* */
```

#### Fields

- `SnapshotBuffer buffer`
- `return buffer`
- `return buffer`
- `int currentIndex`  
  _private_
- `int currentTickIndex`  
  _private_
- `int i`
- `int i`
- `int i`
- `int index`
- `int maxRel`
- `int maxRel`
- `int maxRel`
- `< newLength`
- `return null`
- `return null`
- `int oldestTickIndex`  
  _private_
- `int oldLength`
- `int relIndex`
- `int relIndex`
- `EntitySnapshot snap`
- `EntitySnapshot snapshot`
- `EntitySnapshot[] snapshots`  
  _private_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `copyOf(this.snapshots, newLength)`
- **method** `new EntitySnapshot()`
- **method** `new EntitySnapshot()`
- **ctor** `for(int i = 0; i < this.snapshots.length; i++)`
- **ctor** `for(int i = oldLength; i < newLength; i++)`
- **ctor** `for(int i = this.oldestTickIndex; i <= this.currentTickIndex; i++)`
- **method** `SnapshotBuffer> getComponentType()`
- **method** `int getCurrentTickIndex()`  
  _public_
- **method** `int getOldestTickIndex()`  
  _public_
- **method** `EntitySnapshot getSnapshot(int tickIndex)`  
  _public_
- **ctor** `getSnapshot(i)`
- **ctor** `getSnapshotBufferComponentType()`
- **method** `EntitySnapshot getSnapshotClamped(int tickIndex)`  
  _public_
- **method** `return getSnapshotRelative(relIndex)`
- **method** `return getSnapshotRelative(relIndex)`
- **method** `EntitySnapshot getSnapshotRelative(int relIndex)`  
  _private_
- **ctor** `if(relIndex < maxRel)`
- **ctor** `if(this.currentIndex != -1 && this.currentTickIndex != tickIndex - 1)`
- **ctor** `if(maxRel >= this.snapshots.length)`
- **ctor** `if(this.snapshots != null && newLength == this.snapshots.length)`
- **ctor** `if(this.snapshots == null)`
- **method** `new IllegalArgumentException("Tick index is in the future")`
- **method** `new IllegalArgumentException("Tick index is in the future")`
- **method** `new IllegalArgumentException("New size is too small: " + newLength)`
- **method** `new IllegalStateException("Snapshots not initialized")`
- **ctor** `init(position, bodyRotation)`
- **method** `boolean isInitialized()`  
  _public_
- **method** `void resize(int newLength)`  
  _public_
- **ctor** `resize(this.snapshots.length)`
- **ctor** `return(this.currentIndex != -1)`
- **method** `new SnapshotBuffer()`
- **method** `void storeSnapshot(int tickIndex, @Nonnull Vector3d position, @Nonnull Vector3f bodyRotation)`  
  _public_

