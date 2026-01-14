# builtin/mounts/MountedComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountedComponent.java`

## Types

### class `MountedComponent`

```java
public class MountedComponent implements Component<EntityStore>
```

#### Fields

- `Vector3f attachmentOffset`  
  _private_
- `BlockMountType blockMountType`  
  _private_
- `MountController controller`  
  _private_
- `boolean isNetworkOutdated`  
  _private_
- `Ref<ChunkStore> mountedToBlock`  
  _private_
- `Ref<EntityStore> mountedToEntity`  
  _private_
- `long mountStartMs`  
  _private_
- `boolean tmp`
- `return tmp`

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `boolean consumeNetworkOutdated()`  
  _public_
- **ctor** `currentTimeMillis()`
- **ctor** `currentTimeMillis()`
- **method** `Vector3f getAttachmentOffset()`  
  _public_
- **method** `BlockMountType getBlockMountType()`  
  _public_
- **method** `MountedComponent> getComponentType()`
- **method** `MountController getControllerType()`  
  _public_
- **ctor** `getMountedComponentType()`
- **method** `long getMountedDurationMs()`  
  _public_
- **method** `Ref<ChunkStore> getMountedToBlock()`  
  _public_
- **method** `Ref<EntityStore> getMountedToEntity()`  
  _public_
- **method** `public MountedComponent(Ref<EntityStore> mountedToEntity, Vector3f attachmentOffset, MountController controller)`
- **method** `public MountedComponent(Ref<ChunkStore> mountedToBlock, Vector3f attachmentOffset, BlockMountType blockMountType)`
- **method** `new MountedComponent(this.mountedToEntity, this.attachmentOffset, this.controller)`
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`

