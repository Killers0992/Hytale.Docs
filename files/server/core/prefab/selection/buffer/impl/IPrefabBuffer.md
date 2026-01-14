# server/core/prefab/selection/buffer/impl/IPrefabBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/buffer/impl/IPrefabBuffer.java`

## Types

### interface `IPrefabBuffer`

```java
public interface IPrefabBuffer
```

#### Fields

- `ColumnPredicate<?> ALL_COLUMNS`  
  _final_
- `int max`
- `return max`
- `int x`
- `int z`

#### Methods / Constructors

- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, int param1Int4, int param1Int5, float param1Float, Holder<ChunkStore> param1Holder, int param1Int6, int param1Int7, int param1Int8, T param1T)`
- **method** `void accept(int param1Int1, int param1Int2, @Nullable Holder<EntityStore>[] param1ArrayOfHolder, T param1T)`
- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, String param1String, boolean param1Boolean1, boolean param1Boolean2, boolean param1Boolean3, PrefabWeights param1PrefabWeights, PrefabRotation param1PrefabRotation, T param1T)`
- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, int param1Int4, byte param1Byte, T param1T)`
- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, int param1Int4, @Nullable Holder<ChunkStore> param1Holder, int param1Int5, int param1Int6, int param1Int7, T param1T, int param1Int8, int param1Int9)`
- **method** `boolean compare(@Nonnull BlockComparingPredicate<T> blockComparingPredicate, @Nonnull T t)`
- **method** `boolean compare(@Nonnull BlockComparingPrefabPredicate<T> blockComparingIterator, @Nonnull T t, @Nonnull IPrefabBuffer secondPrefab)`
- **ctor** `for(PrefabRotation rotation : PrefabRotation.VALUES)`
- **method** `void forEach(@Nonnull ColumnPredicate<T> paramColumnPredicate, @Nonnull BlockConsumer<T> paramBlockConsumer, @Nullable EntityConsumer<T> paramEntityConsumer, @Nullable ChildConsumer<T> paramChildConsumer, @Nonnull T paramT)`
- **method** `void forEachRaw(@Nonnull ColumnPredicate<T> paramColumnPredicate, @Nonnull RawBlockConsumer<T> paramRawBlockConsumer, @Nonnull FluidConsumer<T> paramFluidConsumer, @Nullable EntityConsumer<T> paramEntityConsumer, @Nullable T paramT)`
- **method** `boolean forEachRaw(@Nonnull ColumnPredicate<T> paramColumnPredicate, @Nonnull RawBlockPredicate<T> paramRawBlockPredicate, @Nonnull FluidPredicate<T> paramFluidPredicate, @Nullable EntityPredicate<T> paramEntityPredicate, @Nullable T paramT)`
- **method** `int getAnchorX()`
- **method** `int getAnchorY()`
- **method** `int getAnchorZ()`
- **method** `int getBlockId(int paramInt1, int paramInt2, int paramInt3)`
- **method** `PrefabBuffer.ChildPrefab[] getChildPrefabs()`
- **method** `int getColumnCount()`
- **method** `int getFiller(int paramInt1, int paramInt2, int paramInt3)`
- **method** `int getMaximumExtend()`  
  _default_
- **method** `int getMaxX()`  
  _default_
- **method** `return getMaxX(PrefabRotation.ROTATION_0)`
- **method** `int getMaxX(@Nonnull PrefabRotation paramPrefabRotation)`
- **method** `int getMaxY()`
- **method** `int getMaxYAt(@Nonnull PrefabRotation paramPrefabRotation, int paramInt1, int paramInt2)`
- **method** `int getMaxZ()`  
  _default_
- **method** `return getMaxZ(PrefabRotation.ROTATION_0)`
- **method** `int getMaxZ(@Nonnull PrefabRotation paramPrefabRotation)`
- **method** `int getMinX()`  
  _default_
- **method** `return getMinX(PrefabRotation.ROTATION_0)`
- **ctor** `getMinX(rotation)`
- **method** `int getMinX(@Nonnull PrefabRotation paramPrefabRotation)`
- **method** `int getMinY()`
- **method** `int getMinYAt(@Nonnull PrefabRotation paramPrefabRotation, int paramInt1, int paramInt2)`
- **method** `int getMinZ()`  
  _default_
- **method** `return getMinZ(PrefabRotation.ROTATION_0)`
- **ctor** `getMinZ(rotation)`
- **method** `int getMinZ(@Nonnull PrefabRotation paramPrefabRotation)`
- **method** `int getRotationIndex(int paramInt1, int paramInt2, int paramInt3)`
- **method** `ColumnPredicate<T> iterateAllColumns()`
- **method** `void release()`
- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, T param1T)`
- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, int param1Int5, Holder<ChunkStore> param1Holder, T param1T)`
- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, float param1Float, Holder<ChunkStore> param1Holder, int param1Int5, int param1Int6, int param1Int7, T param1T)`
- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, byte param1Byte, T param1T)`
- **method** `boolean test(int param1Int1, int param1Int2, @Nonnull Holder<EntityStore>[] param1ArrayOfHolder, T param1T)`
- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, Holder<ChunkStore> param1Holder1, float param1Float1, int param1Int5, int param1Int6, int param1Int7, Holder<ChunkStore> param1Holder2, float param1Float2, int param1Int8, int param1Int9, T param1T)`
- **method** `new UnsupportedOperationException("Not implemented! Please implement some inefficient default here!")`

### interface `ColumnPredicate`

```java
static interface ColumnPredicate
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, T param1T)`

### interface `BlockComparingPredicate`

```java
static interface BlockComparingPredicate
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, int param1Int5, Holder<ChunkStore> param1Holder, T param1T)`

### interface `RawBlockPredicate`

```java
static interface RawBlockPredicate
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, float param1Float, Holder<ChunkStore> param1Holder, int param1Int5, int param1Int6, int param1Int7, T param1T)`

### interface `FluidPredicate`

```java
static interface FluidPredicate
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, byte param1Byte, T param1T)`

### interface `EntityPredicate`

```java
static interface EntityPredicate
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, @Nonnull Holder<EntityStore>[] param1ArrayOfHolder, T param1T)`

### interface `BlockComparingPrefabPredicate`

```java
static interface BlockComparingPrefabPredicate
```

#### Methods / Constructors

- **method** `boolean test(int param1Int1, int param1Int2, int param1Int3, int param1Int4, Holder<ChunkStore> param1Holder1, float param1Float1, int param1Int5, int param1Int6, int param1Int7, Holder<ChunkStore> param1Holder2, float param1Float2, int param1Int8, int param1Int9, T param1T)`

### interface `RawBlockConsumer`

```java
static interface RawBlockConsumer
```

#### Methods / Constructors

- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, int param1Int4, int param1Int5, float param1Float, Holder<ChunkStore> param1Holder, int param1Int6, int param1Int7, int param1Int8, T param1T)`

### interface `EntityConsumer`

```java
static interface EntityConsumer
```

#### Methods / Constructors

- **method** `void accept(int param1Int1, int param1Int2, @Nullable Holder<EntityStore>[] param1ArrayOfHolder, T param1T)`

### interface `ChildConsumer`

```java
static interface ChildConsumer
```

#### Methods / Constructors

- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, String param1String, boolean param1Boolean1, boolean param1Boolean2, boolean param1Boolean3, PrefabWeights param1PrefabWeights, PrefabRotation param1PrefabRotation, T param1T)`

### interface `FluidConsumer`

```java
static interface FluidConsumer
```

#### Methods / Constructors

- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, int param1Int4, byte param1Byte, T param1T)`

### interface `BlockConsumer`

```java
static interface BlockConsumer
```

#### Methods / Constructors

- **method** `void accept(int param1Int1, int param1Int2, int param1Int3, int param1Int4, @Nullable Holder<ChunkStore> param1Holder, int param1Int5, int param1Int6, int param1Int7, T param1T, int param1Int8, int param1Int9)`

