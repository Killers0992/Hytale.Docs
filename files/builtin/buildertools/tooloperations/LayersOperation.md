# builtin/buildertools/tooloperations/LayersOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/LayersOperation.java`

## Types

### class `LayersOperation`

```java
public class LayersOperation extends ToolOperation /* */
```

#### Fields

- `int brushDensity`  
  _final_
- `int currentBlock`
- `Vector3i depthDirection`  
  _final_
- `boolean enableLayerThree`  
  _final_
- `boolean enableLayerTwo`  
  _final_
- `boolean failed`  
  _private_
- `return false`
- `return false`
- `HeadRotation headRotationComponent`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `BlockPattern layerOneBlockPattern`  
  _final_
- `int layerOneLength`  
  _final_
- `BlockPattern layerThreeBlockPattern`  
  _final_
- `int layerThreeDepthEnd`  
  _final_
- `int layerThreeLength`  
  _final_
- `BlockPattern layerTwoBlockPattern`  
  _final_
- `int layerTwoDepthEnd`  
  _final_
- `int layerTwoLength`  
  _final_
- `int maxDepthNecessary`  
  _final_
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `boolean attemptSetBlock(int x, int y, int z, int depth)`  
  _public_
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **method** `boolean execute0(int x, int y, int z)`
- **ctor** `for(int i = 0; i < this.maxDepthNecessary; i++)`
- **ctor** `for(int i = 0; i < this.maxDepthNecessary; i++)`
- **ctor** `for(int i = 0; i < this.maxDepthNecessary; i++)`
- **ctor** `for(int i = 0; i < this.maxDepthNecessary; i++)`
- **ctor** `for(int i = 0; i < this.maxDepthNecessary; i++)`
- **ctor** `for(int i = 0; i < this.maxDepthNecessary; i++)`
- **ctor** `get("cLayerOneMaterial")`
- **ctor** `get("fLayerTwoMaterial")`
- **ctor** `get("iLayerThreeMaterial")`
- **ctor** `getAxisDirection()`
- **ctor** `getBlock(x, y, z)`
- **ctor** `if(this.enableLayerThree && !this.enableLayerTwo)`
- **ctor** `if(this.failed)`
- **ctor** `if(currentBlock <= 0)`
- **ctor** `if(this.depthDirection.x == 1)`
- **method** `else if(this.depthDirection.x == -1)`
- **method** `else if(this.depthDirection.y == 1)`
- **method** `else if(this.depthDirection.y == -1)`
- **method** `else if(this.depthDirection.z == 1)`
- **method** `else if(this.depthDirection.z == -1)`
- **ctor** `if(depth < this.layerOneLength)`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **method** `public LayersOperation(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, @Nonnull BuilderToolOnUseInteraction packet, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `super(ref, packet, componentAccessor)`

