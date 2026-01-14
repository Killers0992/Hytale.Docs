# math/shape/Box2D.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Box2D.java`

## Types

### class `Box2D`

```java
public class Box2D implements Shape2D /* */
```

#### Fields

- `BuilderCodec<Box2D> CODEC`  
  _final_
- `Vector2d max`  
  _final_
- `Vector2d min`  
  _final_
- `double t`
- `double t`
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
- `double x`
- `double x`
- `double y`
- `double y`

#### Methods / Constructors

- **ctor** `add(pos)`
- **ctor** `add(pos)`
- **ctor** `add(extentX, extentY)`
- **ctor** `assign(box.min)`
- **ctor** `assign(box.max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(xMin, yMin)`
- **ctor** `assign(xMax, yMax)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **method** `Box2D assign(@Nonnull Box2D other)`  
  _public_
- **ctor** `assign(other.min)`
- **ctor** `assign(other.max)`
- **method** `public Box2D(@Nonnull Box2D box)`
- **method** `public Box2D(@Nonnull Vector2d min, @Nonnull Vector2d max)`
- **method** `public Box2D(double xMin, double yMin, double xMax, double yMax)`
- **method** `public Box2D()`
- **ctor** `build()`
- **ctor** `ceil()`
- **method** `boolean containsPosition(@Nonnull Vector2d origin, @Nonnull Vector2d position)`  
  _public_
- **method** `boolean containsPosition(@Nonnull Vector2d origin, double xx, double yy)`  
  _public_
- **method** `Box2D extend(double extentX, double extentY)`  
  _public_
- **method** `Box2D extendToInt()`  
  _public_
- **ctor** `floor()`
- **method** `Box2D getBox(double x, double y)`  
  _public_
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getY()`
- **method** `double height()`  
  _public_
- **ctor** `if(this.min.x > this.max.x)`
- **ctor** `if(this.min.y > this.max.y)`
- **ctor** `if(v.x < 0.0D)`
- **method** `else if(v.x > 0.0D)`
- **ctor** `if(v.y < 0.0D)`
- **method** `else if(v.y > 0.0D)`
- **method** `boolean isIntersecting(@Nonnull Box2D other)`  
  _public_
- **method** `Box2D minkowskiSum(@Nonnull Box2D bb)`  
  _public_
- **method** `Box2D normalize()`  
  _public_
- **method** `Box2D offset(@Nonnull Vector2d pos)`  
  _public_
- **ctor** `return(this.min.x <= other.max.x && other.min.x <= this.max.x && this.min.y <= other.max.y && other.min.y <= this.max.y)`
- **method** `Box2D setEmpty()`  
  _public_
- **method** `Box2D setMinMax(@Nonnull Vector2d min, @Nonnull Vector2d max)`  
  _public_
- **method** `Box2D setMinMax(@Nonnull double[] min, @Nonnull double[] max)`  
  _public_
- **method** `Box2D setMinMax(@Nonnull float[] min, @Nonnull float[] max)`  
  _public_
- **ctor** `setMinMax(Double.MAX_VALUE, -1.7976931348623157E308D)`
- **method** `Box2D setMinMax(double min, double max)`  
  _public_
- **ctor** `subtract(bb.max)`
- **ctor** `subtract(bb.min)`
- **ctor** `subtract(extentX, extentY)`
- **method** `Box2D sweep(@Nonnull Vector2d v)`  
  _public_
- **ctor** `this()`
- **ctor** `this()`
- **ctor** `this()`
- **method** `String toString()`  
  _public_
- **method** `Box2D union(@Nonnull Box2D bb)`  
  _public_
- **method** `new Vector2d()`
- **method** `new Vector2d()`
- **method** `double width()`  
  _public_

