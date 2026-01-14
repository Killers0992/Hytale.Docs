# math/hitdetection/projection/OrthogonalProjectionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/hitdetection/projection/OrthogonalProjectionProvider.java`

## Types

### class `OrthogonalProjectionProvider`

```java
public class OrthogonalProjectionProvider implements MatrixProvider /* */
```

#### Fields

- `double bottom`  
  _protected_
- `BuilderCodec<OrthogonalProjectionProvider> CODEC`  
  _final_
- `double far`  
  _protected_
- `boolean invalid`  
  _protected_
- `double left`  
  _protected_
- `Matrix4d matrix`  
  _final_
- `double near`  
  _protected_
- `double pitch`  
  _protected_
- `double right`  
  _protected_
- `double roll`  
  _protected_
- `Matrix4d rotMatrix`  
  _final_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `double top`  
  _protected_
- `double yaw`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Matrix4d getMatrix()`  
  _public_
- **method** `double getRange()`  
  _public_
- **ctor** `if(this.invalid)`
- **method** `new Matrix4d()`
- **method** `public OrthogonalProjectionProvider()`
- **method** `public OrthogonalProjectionProvider(Matrix4d matrix, double left, double right, double bottom, double top, double near, double far, double yaw, double pitch, double roll)`
- **ctor** `projectionOrtho(this.left, this.right, this.bottom, this.top, this.near, this.far)`
- **ctor** `rotateAxis(this.roll, 0.0D, 0.0D, 1.0D, this.rotMatrix)`
- **ctor** `rotateAxis(this.pitch, 1.0D, 0.0D, 0.0D, this.rotMatrix)`
- **ctor** `rotateAxis(this.yaw, 0.0D, 1.0D, 0.0D, this.rotMatrix)`
- **method** `OrthogonalProjectionProvider setBottom(double bottom)`  
  _public_
- **method** `OrthogonalProjectionProvider setFar(double far)`  
  _public_
- **method** `OrthogonalProjectionProvider setLeft(double left)`  
  _public_
- **method** `OrthogonalProjectionProvider setNear(double near)`  
  _public_
- **method** `OrthogonalProjectionProvider setRight(double right)`  
  _public_
- **method** `OrthogonalProjectionProvider setRotation(double yaw, double pitch, double roll)`  
  _public_
- **method** `OrthogonalProjectionProvider setTop(double top)`  
  _public_
- **method** `String toString()`  
  _public_

