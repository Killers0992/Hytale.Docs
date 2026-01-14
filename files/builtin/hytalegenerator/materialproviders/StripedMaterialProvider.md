# builtin/hytalegenerator/materialproviders/StripedMaterialProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/StripedMaterialProvider.java`

## Types

### class `StripedMaterialProvider`

```java
public class StripedMaterialProvider extends MaterialProvider<V>
```

#### Fields

- `int bottomY`  
  _final_
- `int i`
- `MaterialProvider<V> materialProvider`  
  _final_
- `return null`
- `Stripe s`
- `Stripe[] stripes`  
  _final_
- `int topY`  
  _final_

#### Methods / Constructors

- **method** `boolean contains(int y)`  
  _public_
- **ctor** `for(int i = 0; i < stripes.size()`
- **ctor** `for(Stripe s : this.stripes)`
- **ctor** `get(i)`
- **method** `V getVoxelTypeAt(@Nonnull MaterialProvider.Context context)`  
  _public_
- **ctor** `getVoxelTypeAt(context)`
- **ctor** `return(y >= this.bottomY && y <= this.topY)`
- **method** `public Stripe(int topY, int bottomY)`
- **method** `public StripedMaterialProvider(@Nonnull MaterialProvider<V> materialProvider, @Nonnull List<Stripe> stripes)`

### class `Stripe`

```java
static class Stripe
```

#### Fields

- `int bottomY`  
  _final_
- `int topY`  
  _final_

#### Methods / Constructors

- **method** `boolean contains(int y)`  
  _public_
- **ctor** `return(y >= this.bottomY && y <= this.topY)`
- **method** `public Stripe(int topY, int bottomY)`

