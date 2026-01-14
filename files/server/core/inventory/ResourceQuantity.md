# server/core/inventory/ResourceQuantity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/inventory/ResourceQuantity.java`

## Types

### class `ResourceQuantity`

```java
public class ResourceQuantity
```

#### Fields

- `return false`
- `return false`
- `ResourceQuantity itemStack`
- `int quantity`  
  _protected_
- `String resourceId`  
  _protected_
- `int result`
- `return result`
- `return true`

#### Methods / Constructors

- **method** `ResourceQuantity clone(int quantity)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `getMatchingResourceType(item, this.resourceId)`
- **method** `int getQuantity()`  
  _public_
- **method** `String getResourceId()`  
  _public_
- **method** `ItemResourceType getResourceType(@Nonnull Item item)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `new IllegalArgumentException("quantity " + quantity + " must be >0!")`
- **ctor** `requireNonNull(resourceId, "resourceId cannot be null!")`
- **method** `public ResourceQuantity(String resourceId, int quantity)`
- **method** `protected ResourceQuantity()`
- **method** `new ResourceQuantity(this.resourceId, quantity)`
- **method** `String toString()`  
  _public_

