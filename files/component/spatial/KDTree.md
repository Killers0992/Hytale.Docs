# component/spatial/KDTree.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/spatial/KDTree.java`

## Types

### class `KDTree`

```java
public class KDTree implements SpatialStructure<T> /* */
```

#### Fields

- `int axis`
- `int axis`
- `int axis`
- `int axis`
- `int axis`
- `int axis`
- `double axisRadius`
- `< bound`
- `< bound`
- `< bound`
- `< bound`
- `< bound`
- `ClosestState<T> closestState`
- `Predicate<T> collectionFilter`  
  _final_
- `int compare`
- `int compare`
- `int compare`
- `int compare`
- `int compare`
- `double component`
- `double component`
- `double component`
- `double component`
- `double component`
- `T data`
- `T data`
- `T data`
- `T data`
- `T data`
- `T data`
- `T data`
- `List<T> data`  
  _private_
- `List<List<T>> dataListPool`  
  _final_
- `int dataListPoolIndex`  
  _private_
- `double distanceSq`
- `double distanceSq`
- `double distanceSq`
- `double distanceSq`  
  _private_
- `double distanceSq`  
  _final_
- `double dx`
- `double dy`
- `double dz`
- `OrderedEntry<T> entry`
- `OrderedEntry<T> entry`
- `ObjectArrayList<OrderedEntry<T>> entryResults`
- `ObjectArrayList<OrderedEntry<T>> entryResults`
- `double halfHeight`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `boolean inCuboid`
- `int left`
- `int left`
- `T leftData`
- `T leftData`
- `int leftSortedIndex`
- `int leftSortedIndex`
- `Vector3d leftVector`
- `Vector3d leftVector`
- `List<T> list`
- `List<T> list`
- `double maxComponent`
- `int mid`
- `int mid`
- `double minComponent`
- `int newDepth`
- `int newDepth`
- `int newDepth`
- `int newDepth`
- `int newDepth`
- `int newDepth`
- `int nextDepth`
- `Node<T> node`
- `return node`
- `KDTree.Node<T> node`  
  _private_
- `Node<T> node1`
- `return node1`
- `double nodeDistanceSq`
- `double nodeDistanceSq`
- `double nodeDistanceSq`
- `List<Node<T>> nodePool`  
  _final_
- `int nodePoolIndex`  
  _private_
- `return null`
- `ObjectListIterator<OrderedEntry<T>> objectListIterator`
- `ObjectListIterator<OrderedEntry<T>> objectListIterator`
- `Node<T> one`  
  _private_
- `double plane`
- `double plane`
- `double plane`
- `double plane`
- `double plane`
- `double plane`
- `double planeDistance`
- `double planeDistance`
- `double planeDistance`
- `Node<T> primary`
- `double radius`
- `double radiusSq`
- `int right`
- `int right`
- `T rightData`
- `T rightData`
- `int rightSortedIndex`
- `int rightSortedIndex`
- `Vector3d rightVector`
- `Vector3d rightVector`
- `Node<T> root`  
  _private_
- `Node<T> secondary`
- `ObjectArrayList<T> set`
- `int size`  
  _private_
- `int sortedIndex`
- `int sortedIndex`
- `int spatialDataSize`
- `Node<T> two`  
  _private_
- `List<T> values`  
  _final_
- `Vector3d vector`
- `Vector3d vector`
- `Vector3d vector`  
  _private_
- `double xzDistanceSq`

#### Methods / Constructors

- **method** `void _internal_ordered3DAxis(@Nonnull List<OrderedEntry<T>> results, @Nullable Node<T> node, @Nonnull Vector3d center, double xSearchRadius, double ySearchRadius, double zSearchRadius, int depth)`  
  _private_
- **ctor** `_internal_ordered3DAxis(results, primary, center, xSearchRadius, ySearchRadius, zSearchRadius, newDepth)`
- **ctor** `_internal_ordered3DAxis(results, secondary, center, xSearchRadius, ySearchRadius, zSearchRadius, newDepth)`
- **ctor** `abs(component - plane)`
- **ctor** `abs(component - plane)`
- **ctor** `abs(component - plane)`
- **ctor** `add(data)`
- **ctor** `add(leftData)`
- **ctor** `add(rightData)`
- **ctor** `add(data)`
- **ctor** `add(data)`
- **ctor** `add(node)`
- **ctor** `add(set)`
- **ctor** `add(data)`
- **ctor** `add(leftData)`
- **ctor** `add(rightData)`
- **ctor** `add(data)`
- **ctor** `add(data)`
- **ctor** `add(data)`
- **ctor** `build0(spatialData, 0, left + 1)`
- **ctor** `build0(spatialData, right, spatialDataSize)`
- **method** `void build0(@Nonnull SpatialData<T> spatialData, int start, int end)`  
  _private_
- **ctor** `build0(spatialData, start, left + 1)`
- **ctor** `build0(spatialData, right, end)`
- **ctor** `clear()`
- **method** `T closest(@Nonnull Vector3d point)`  
  _public_
- **ctor** `closest0(closestState, this.root, point, 0)`
- **method** `void closest0(@Nonnull ClosestState<T> closestState, @Nullable Node<T> node, @Nonnull Vector3d vector, int depth)`  
  _private_
- **ctor** `closest0(closestState, node.one, vector, newDepth)`
- **ctor** `closest0(closestState, node.two, vector, newDepth)`
- **ctor** `closest0(closestState, node.two, vector, newDepth)`
- **ctor** `closest0(closestState, node.one, vector, newDepth)`
- **method** `public ClosestState(KDTree.Node<T> node, double distanceSq)`
- **method** `void collect(@Nonnull Vector3d center, double radius, @Nonnull List<T> results)`  
  _public_
- **ctor** `collect0(results, this.root, center, distanceSq, 0)`
- **method** `void collect0(@Nonnull List<T> results, @Nullable Node<T> node, @Nonnull Vector3d vector, double distanceSq, int depth)`  
  _private_
- **ctor** `collect0(results, node.one, vector, distanceSq, newDepth)`
- **ctor** `collect0(results, node.two, vector, distanceSq, newDepth)`
- **ctor** `collect0(results, node.two, vector, distanceSq, newDepth)`
- **ctor** `collect0(results, node.one, vector, distanceSq, newDepth)`
- **method** `void collectBox(@Nonnull Vector3d min, @Nonnull Vector3d max, @Nonnull List<T> results)`  
  _public_
- **ctor** `collectBox0(results, this.root, min, max, 0)`
- **method** `void collectBox0(@Nonnull List<T> results, @Nullable Node<T> node, @Nonnull Vector3d min, @Nonnull Vector3d max, int depth)`  
  _private_
- **ctor** `collectBox0(results, node.one, min, max, newDepth)`
- **ctor** `collectBox0(results, node.two, min, max, newDepth)`
- **method** `void collectCylinder(@Nonnull Vector3d center, double radius, double height, @Nonnull List<T> results)`  
  _public_
- **ctor** `collectCylinder0(results, this.root, center, radiusSq, halfHeight, radius, 0)`
- **method** `void collectCylinder0(@Nonnull List<T> results, @Nullable Node<T> node, @Nonnull Vector3d center, double radiusSq, double halfHeight, double radius, int depth)`  
  _private_
- **ctor** `collectCylinder0(results, node.one, center, radiusSq, halfHeight, radius, newDepth)`
- **ctor** `collectCylinder0(results, node.two, center, radiusSq, halfHeight, radius, newDepth)`
- **ctor** `collectCylinder0(results, node.two, center, radiusSq, halfHeight, radius, newDepth)`
- **ctor** `collectCylinder0(results, node.one, center, radiusSq, halfHeight, radius, newDepth)`
- **ctor** `compare(node.vector, vector, axis)`
- **ctor** `compare(node.vector, vector, axis)`
- **ctor** `compare(node.vector, center, axis)`
- **ctor** `compare(node.vector, vector, axis)`
- **ctor** `compare(node.vector, center, axis)`
- **method** `int compare(@Nonnull Vector3d v1, @Nonnull Vector3d v2, int axis)`  
  _static_
- **ctor** `distanceSquaredTo(vector)`
- **ctor** `distanceSquaredTo(vector)`
- **ctor** `distanceSquaredTo(vector)`
- **ctor** `distanceSquaredTo(center)`
- **method** `String dump()`  
  _public_
- **method** `String dump(int depth)`  
  _public_
- **ctor** `for(int i = 0; i < this.dataListPoolIndex; i++)`
- **ctor** `for(ObjectListIterator<OrderedEntry<T>> objectListIterator = entryResults.iterator()`
- **ctor** `for(int i = 0, bound = entry.values.size()`
- **ctor** `for(ObjectListIterator<OrderedEntry<T>> objectListIterator = entryResults.iterator()`
- **ctor** `for(int i = 0, bound = entry.values.size()`
- **ctor** `for(int i = 0, bound = node.data.size()`
- **ctor** `for(int i = 0, bound = node.data.size()`
- **ctor** `for(int i = 0, bound = node.data.size()`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(this.nodePoolIndex++)`
- **ctor** `get(this.dataListPoolIndex++)`
- **ctor** `get(node.vector, axis)`
- **ctor** `get(closestState.node.vector, axis)`
- **ctor** `get(i)`
- **ctor** `get(node.vector, axis)`
- **ctor** `get(vector, axis)`
- **ctor** `get(i)`
- **ctor** `get(node.vector, axis)`
- **ctor** `get(center, axis)`
- **ctor** `get(i)`
- **ctor** `get(node.vector, axis)`
- **ctor** `get(min, axis)`
- **ctor** `get(max, axis)`
- **ctor** `get(node.vector, axis)`
- **ctor** `get(vector, axis)`
- **ctor** `get(node.vector, axis)`
- **ctor** `get(center, axis)`
- **method** `double get(@Nonnull Vector3d v, int axis)`  
  _static_
- **ctor** `getData(sortedIndex)`
- **ctor** `getData(leftSortedIndex)`
- **ctor** `getData(rightSortedIndex)`
- **ctor** `getData(sortedIndex)`
- **ctor** `getData(leftSortedIndex)`
- **ctor** `getData(rightSortedIndex)`
- **ctor** `getFirst()`
- **ctor** `getPooledDataList()`
- **method** `List<T> getPooledDataList()`  
  _private_
- **ctor** `getPooledDataList()`
- **ctor** `getPooledNode(vector, list)`
- **method** `Node<T> getPooledNode(Vector3d vector, List<T> data)`  
  _private_
- **ctor** `getPooledNode(vector, list)`
- **ctor** `getPooledNode(vector, list)`
- **ctor** `getSortedIndex(mid)`
- **ctor** `getSortedIndex(left)`
- **ctor** `getSortedIndex(right)`
- **ctor** `getSortedIndex(mid)`
- **ctor** `getSortedIndex(left)`
- **ctor** `getSortedIndex(right)`
- **ctor** `getVector(sortedIndex)`
- **ctor** `getVector(leftSortedIndex)`
- **ctor** `getVector(rightSortedIndex)`
- **ctor** `getVector(sortedIndex)`
- **ctor** `getVector(leftSortedIndex)`
- **ctor** `getVector(rightSortedIndex)`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(spatialDataSize == 0)`
- **ctor** `if(node.one == null)`
- **method** `else if(node.two == null)`
- **ctor** `if(distanceSq < closestState.distanceSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(planeDistance * planeDistance < closestState.distanceSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(nodeDistanceSq < distanceSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(planeDistance * planeDistance < distanceSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(xzDistanceSq <= radiusSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(compare < 0)`
- **ctor** `if(maxComponent >= plane)`
- **ctor** `if(minComponent <= plane)`
- **ctor** `if(nodeDistanceSq < distanceSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(planeDistance * planeDistance < distanceSq)`
- **ctor** `if(compare < 0)`
- **ctor** `if(inCuboid)`
- **method** `new IllegalArgumentException("Invalid axis: " + axis)`
- **method** `new IllegalArgumentException("Invalid axis: " + axis)`
- **method** `public KDTree(@Nonnull Predicate<T> collectionFilter)`
- **ctor** `next()`
- **ctor** `next()`
- **method** `public Node(Vector3d vector, List<T> data)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList(1)`
- **method** `void ordered(@Nonnull Vector3d center, double radius, @Nonnull List<T> results)`  
  _public_
- **method** `void ordered0(@Nonnull List<OrderedEntry<T>> results, @Nullable Node<T> node, @Nonnull Vector3d vector, double distanceSq, int depth)`  
  _private_
- **ctor** `ordered0(results, node.one, vector, distanceSq, newDepth)`
- **ctor** `ordered0(results, node.two, vector, distanceSq, newDepth)`
- **ctor** `ordered0(results, node.two, vector, distanceSq, newDepth)`
- **ctor** `ordered0(results, node.one, vector, distanceSq, newDepth)`
- **method** `void ordered3DAxis(@Nonnull Vector3d center, double xSearchRadius, double YSearchRadius, double zSearchRadius, @Nonnull List<T> results)`  
  _public_
- **method** `public OrderedEntry(double distanceSq, List<T> values)`
- **ctor** `put0(this.root, vector, list, 0)`
- **method** `void put0(@Nonnull Node<T> node, @Nonnull Vector3d vector, @Nonnull List<T> list, int axis)`  
  _private_
- **method** `void rebuild(@Nonnull SpatialData<T> spatialData)`  
  _public_
- **ctor** `reset(vector, data)`
- **method** `void reset(Vector3d vector, List<T> data)`  
  _public_
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **ctor** `sortMorton()`
- **ctor** `switch(axis)`
- **ctor** `switch(axis)`
- **ctor** `while(left >= 0)`
- **ctor** `while(right < spatialDataSize)`
- **ctor** `while(left >= start)`
- **ctor** `while(right < end)`

### class `Node`

```java
static class Node
```

#### Fields

- `List<T> data`  
  _private_
- `int nextDepth`
- `Node<T> one`  
  _private_
- `Node<T> two`  
  _private_
- `Vector3d vector`  
  _private_

#### Methods / Constructors

- **method** `String dump(int depth)`  
  _public_
- **method** `public Node(Vector3d vector, List<T> data)`
- **method** `void reset(Vector3d vector, List<T> data)`  
  _public_

### class `ClosestState`

```java
static class ClosestState
```

#### Fields

- `double distanceSq`  
  _private_
- `KDTree.Node<T> node`  
  _private_

#### Methods / Constructors

- **method** `public ClosestState(KDTree.Node<T> node, double distanceSq)`

### class `OrderedEntry`

```java
static class OrderedEntry
```

#### Fields

- `double distanceSq`  
  _final_
- `List<T> values`  
  _final_

#### Methods / Constructors

- **method** `public OrderedEntry(double distanceSq, List<T> values)`

