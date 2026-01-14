# math/hitdetection/projection/FrustumProjectionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/hitdetection/projection/FrustumProjectionProvider.java`

## Types

### class `FrustumProjectionProvider`

```java
public class FrustumProjectionProvider implements MatrixProvider /* */
```

#### Fields

- `double bottom`  
  _protected_
- `BuilderCodec<FrustumProjectionProvider> CODEC`  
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
- **method** `public FrustumProjectionProvider()`
- **method** `public FrustumProjectionProvider(Matrix4d matrix, double left, double right, double bottom, double top, double near, double far)`
- **method** `Matrix4d getMatrix()`  
  _public_
- **ctor** `if(this.invalid)`
- **method** `new Matrix4d()`
- **ctor** `projectionFrustum(this.left, this.right, this.bottom, this.top, this.near, this.far)`
- **ctor** `rotateAxis(this.pitch, 1.0D, 0.0D, 0.0D, this.rotMatrix)`
- **ctor** `rotateAxis(this.yaw, 0.0D, 1.0D, 0.0D, this.rotMatrix)`
- **ctor** `rotateAxis(this.roll, 0.0D, 0.0D, 1.0D, this.rotMatrix)`
- **method** `FrustumProjectionProvider setBottom(double bottom)`  
  _public_
- **method** `FrustumProjectionProvider setFar(double far)`  
  _public_
- **method** `FrustumProjectionProvider setLeft(double left)`  
  _public_
- **method** `FrustumProjectionProvider setNear(double near)`  
  _public_
- **method** `FrustumProjectionProvider setRight(double right)`  
  _public_
- **method** `FrustumProjectionProvider setRotation(double yaw, double pitch, double roll)`  
  _public_
- **method** `FrustumProjectionProvider setTop(double top)`  
  _public_

