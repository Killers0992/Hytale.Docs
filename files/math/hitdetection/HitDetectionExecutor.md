# math/hitdetection/HitDetectionExecutor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/hitdetection/HitDetectionExecutor.java`

## Types

### class `HitDetectionExecutor`

```java
public class HitDetectionExecutor
```

#### Fields

- `Vector4dBufferList auxillaryList`
- `HitDetectionBuffer buffer`  
  _final_
- `double component`
- `Quad4d[] CUBE_QUADS`  
  _final_
- `double distanceSquared`
- `double dx`
- `double dy`
- `double dz`
- `return false`
- `return false`
- `return false`
- `return false`
- `Vector4d hit`
- `Vector4d hit`
- `int i`
- `int i`
- `Vector4d initialVertex`
- `boolean inside`
- `Matrix4d invPvMatrix`  
  _final_
- `double lerp`
- `HytaleLogger log`  
  _final_
- `LineOfSightProvider losProvider`  
  _private_
- `int maxRayTests`  
  _private_
- `double minDistanceSquared`
- `Vector4d origin`  
  _final_
- `double previousComponent`
- `boolean previousInside`
- `Vector4d previousVertex`
- `Matrix4d projectionMatrix`
- `MatrixProvider projectionProvider`  
  _private_
- `Matrix4d pvmMatrix`  
  _final_
- `Quad4d quad`
- `throw t`
- `int testsDone`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `Triangle4d triangle`
- `return true`
- `return true`
- `Vector4d vertex`
- `Vector4d[] VERTEX_POINTS`  
  _final_
- `Vector4dBufferList vertices`
- `Matrix4d viewMatrix`
- `MatrixProvider viewProvider`  
  _private_

#### Methods / Constructors

- **ctor** `assign(x, y, z, 1.0D)`
- **ctor** `assign(hit)`
- **ctor** `assign(vertex)`
- **ctor** `catch(Throwable t)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `boolean clipPolygonAxis(int componentIndex)`  
  _private_
- **ctor** `clipPolygonComponent(this.buffer.vertexList1, componentIndex, 1.0D, this.buffer.vertexList2)`
- **ctor** `clipPolygonComponent(this.buffer.vertexList2, componentIndex, -1.0D, this.buffer.vertexList1)`
- **method** `void clipPolygonComponent(@Nonnull Vector4dBufferList vertices, int componentIndex, double componentFactor, @Nonnull Vector4dBufferList result)`  
  _static_
- **ctor** `for(Quad4d quad : model)`
- **ctor** `for(int i = 0; i < vertices.size()`
- **ctor** `forEnclosingClass()`
- **ctor** `get(0)`
- **ctor** `get(i)`
- **method** `Vector4d getHitLocation()`  
  _public_
- **ctor** `getMatrix()`
- **ctor** `getMatrix()`
- **ctor** `getRandom(this.buffer.random, hit)`
- **ctor** `getRandom(this.buffer.random, hit)`
- **method** `new HitDetectionBuffer()`
- **ctor** `if(testsDone++ == this.maxRayTests)`
- **ctor** `if(this.buffer.containsFully)`
- **ctor** `if(inside ^ previousInside)`
- **ctor** `if(inside)`
- **method** `boolean insideFrustum()`  
  _protected_
- **ctor** `invert()`
- **ctor** `isEmpty()`
- **ctor** `log("Error occured during Hit Detection execution. Dumping parameters!")`
- **ctor** `log("this = %s", this)`
- **ctor** `log("modelMatrix = %s", modelMatrix)`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **ctor** `multiply(viewMatrix)`
- **ctor** `multiply(modelMatrix)`
- **ctor** `multiply(point, this.buffer.transformedPoint)`
- **ctor** `multiply(hit)`
- **ctor** `multiply(this.pvmMatrix, this.buffer.transformedQuad)`
- **ctor** `multiply(hit)`
- **ctor** `perspectiveTransform()`
- **ctor** `perspectiveTransform()`
- **ctor** `return(minDistanceSquared != Double.POSITIVE_INFINITY)`
- **method** `HitDetectionExecutor setLineOfSightProvider(LineOfSightProvider losProvider)`  
  _public_
- **method** `HitDetectionExecutor setMaxRayTests(int maxRayTests)`  
  _public_
- **method** `HitDetectionExecutor setOrigin(double x, double y, double z)`  
  _public_
- **method** `HitDetectionExecutor setProjectionProvider(MatrixProvider provider)`  
  _public_
- **method** `void setupMatrices(@Nonnull Matrix4d modelMatrix)`  
  _private_
- **ctor** `setupMatrices(modelMatrix)`
- **ctor** `setupMatrices(modelMatrix)`
- **method** `HitDetectionExecutor setViewProvider(MatrixProvider provider)`  
  _public_
- **method** `boolean test(@Nonnull Vector4d point, @Nonnull Matrix4d modelMatrix)`  
  _public_
- **method** `boolean test(@Nonnull Quad4d[] model, @Nonnull Matrix4d modelMatrix)`  
  _public_
- **ctor** `test(this.origin.x, this.origin.y, this.origin.z, hit.x, hit.y, hit.z)`
- **method** `return testModel(model)`
- **method** `boolean testModel(@Nonnull Quad4d[] model)`  
  _private_
- **method** `return testPoint(point)`
- **method** `boolean testPoint(@Nonnull Vector4d point)`  
  _private_
- **method** `String toString()`  
  _public_
- **method** `new Vector4d()`

