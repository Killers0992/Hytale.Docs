# common/map/DefaultMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/map/DefaultMap.java`

## Types

### class `DefaultMap`

```java
public class DefaultMap implements Map<K, V> /* */
```

#### Fields

- `boolean allowReplacing`  
  _final_
- `V defaultValue`  
  _private_
- `V> delegate`
- `return false`
- `return false`
- `return false`
- `return false`
- `return null`
- `V oldValue`
- `boolean replaceNullWithDefault`  
  _final_
- `int result`
- `return result`
- `?> that`
- `return true`
- `V value`

#### Methods / Constructors

- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **method** `V compute(K key, @Nonnull BiFunction<? super K, ? super V, ? extends V> remappingFunction)`  
  _public_
- **ctor** `compute(key, remappingFunction)`
- **method** `V computeIfAbsent(K key, @Nonnull Function<? super K, ? extends V> mappingFunction)`  
  _public_
- **ctor** `computeIfAbsent(key, mappingFunction)`
- **method** `V computeIfPresent(K key, @Nonnull BiFunction<? super K, ? super V, ? extends V> remappingFunction)`  
  _public_
- **ctor** `computeIfPresent(key, remappingFunction)`
- **method** `boolean containsKey(Object key)`  
  _public_
- **ctor** `containsKey(key)`
- **method** `boolean containsValue(Object value)`  
  _public_
- **ctor** `containsValue(value)`
- **method** `public DefaultMap(V defaultValue)`
- **method** `public DefaultMap(V defaultValue, Map<K, V> delegate)`
- **method** `public DefaultMap(V defaultValue, Map<K, V> delegate, boolean allowReplacing)`
- **method** `public DefaultMap(V defaultValue, Map<K, V> delegate, boolean allowReplacing, boolean replaceNullWithDefault)`
- **method** `V>> entrySet()`
- **ctor** `entrySet()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `void forEach(BiConsumer<? super K, ? super V> action)`  
  _public_
- **ctor** `forEach(action)`
- **method** `V get(@Nullable Object key)`  
  _public_
- **ctor** `get(key)`
- **method** `V getDefaultValue()`  
  _public_
- **method** `V> getDelegate()`
- **method** `V getOrDefault(Object key, V defaultValue)`  
  _public_
- **ctor** `getOrDefault(key, defaultValue)`
- **method** `int hashCode()`  
  _public_
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `Set<K> keySet()`  
  _public_
- **ctor** `keySet()`
- **method** `V merge(K key, @Nonnull V value, @Nonnull BiFunction<? super V, ? super V, ? extends V> remappingFunction)`  
  _public_
- **ctor** `merge(key, value, remappingFunction)`
- **method** `V put(K key, V value)`  
  _public_
- **ctor** `put(key, value)`
- **method** `void putAll(@Nonnull Map<? extends K, ? extends V> m)`  
  _public_
- **ctor** `putAll(m)`
- **ctor** `putIfAbsent(key, value)`
- **method** `V putIfAbsent(K key, V value)`  
  _public_
- **ctor** `putIfAbsent(key, value)`
- **method** `V remove(Object key)`  
  _public_
- **ctor** `remove(key)`
- **method** `boolean remove(Object key, Object value)`  
  _public_
- **ctor** `remove(key, value)`
- **method** `boolean replace(K key, V oldValue, V newValue)`  
  _public_
- **ctor** `replace(key, oldValue, newValue)`
- **method** `V replace(K key, V value)`  
  _public_
- **ctor** `replace(key, value)`
- **method** `void replaceAll(BiFunction<? super K, ? super V, ? extends V> function)`  
  _public_
- **ctor** `replaceAll(function)`
- **method** `void setDefaultValue(V defaultValue)`  
  _public_
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **ctor** `this(defaultValue, delegate, true)`
- **ctor** `this(defaultValue, delegate, allowReplacing, true)`
- **method** `String toString()`  
  _public_
- **method** `Collection<V> values()`  
  _public_
- **ctor** `values()`

