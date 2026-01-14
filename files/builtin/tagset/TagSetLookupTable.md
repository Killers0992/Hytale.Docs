# builtin/tagset/TagSetLookupTable.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/tagset/TagSetLookupTable.java`

## Types

### class `TagSetLookupTable`

```java
public class TagSetLookupTable extends TagSet>
```

#### Fields

- `Object2IntMap.Entry<String> entry`
- `String[] excludedTags`
- `String[] excludedTagSets`
- `int id`
- `String[] includedTags`
- `String[] includedTagSets`
- `int index`
- `int index`
- `IntSet intSet`
- `return intSet`
- `ObjectIterator<Object2IntMap.Entry<String>> it`
- `IntArrayList path`
- `IntSet s`
- `IntOpenHashSet set`
- `Int2ObjectMap<IntSet> tagMatcher`  
  _private_
- `TagSet tagSet`
- `int tagSetIndex`

#### Methods / Constructors

- **ctor** `accept(s)`
- **ctor** `accept(index)`
- **ctor** `add(index)`
- **ctor** `add(tagSetIndex)`
- **ctor** `catch(IllegalStateException e)`
- **ctor** `clear()`
- **ctor** `consumeSet(tag, tagSetMap, tagSetIndexMap, tagIndexMap, path, set::addAll)`
- **ctor** `consumeSet(tag, tagSetMap, tagSetIndexMap, tagIndexMap, path, set::removeAll)`
- **method** `void consumeSet(String tag, @Nonnull Map<String, T> tagSetMap, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap, @Nonnull IntArrayList path, @Nonnull Consumer<IntSet> predicate)`  
  _private_
- **ctor** `consumeTag(tag, tagSet, tagIndexMap, set::add)`
- **ctor** `consumeTag(tag, tagSet, tagIndexMap, set::remove)`
- **method** `void consumeTag(@Nonnull String tag, @Nonnull T tagSet, @Nonnull Object2IntMap<String> tagIndexMap, @Nonnull IntConsumer predicate)`  
  _private_
- **ctor** `createTagMap(tagSetMap, tagSetIndexMap, tagIndexMap)`
- **method** `void createTagMap(@Nonnull Map<String, T> tagSetMap, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap)`  
  _private_
- **method** `IntSet createTagSet(@Nonnull T tagSet, @Nonnull Map<String, T> tagSetMap, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap, @Nonnull IntArrayList path)`  
  _private_
- **ctor** `fastIterator(tagIndexMap)`
- **ctor** `for(String tag : includedTagSets)`
- **ctor** `for(String tag : excludedTagSets)`
- **ctor** `for(String tag : includedTags)`
- **ctor** `for(String tag : excludedTags)`
- **ctor** `get(tagSetIndex)`
- **ctor** `get(identifier)`
- **ctor** `getExcludedTags()`
- **ctor** `getExcludedTagSets()`
- **method** `Int2ObjectMap<IntSet> getFlattenedSet()`  
  _public_
- **ctor** `getIncludedTags()`
- **ctor** `getIncludedTagSets()`
- **ctor** `getOrCreateTagSet(tag, tagSetMap, tagSetIndexMap, tagIndexMap, path)`
- **method** `IntSet getOrCreateTagSet(String identifier, @Nonnull Map<String, T> tagSetMap, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap, @Nonnull IntArrayList path)`  
  _private_
- **ctor** `getOrDefault(key, -1)`
- **ctor** `getOrDefault(tag, -1)`
- **ctor** `getOrDefault(identifier, -1)`
- **ctor** `if(includedTagSets != null)`
- **ctor** `if(excludedTagSets != null)`
- **ctor** `if(includedTags != null)`
- **ctor** `if(excludedTags != null)`
- **ctor** `if(s != null)`
- **ctor** `if(index >= 0)`
- **ctor** `if(tagSet != null)`
- **method** `new IllegalStateException(key + ": ", e)`
- **method** `new IllegalStateException("Cyclic reference to set detected: " + identifier)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new IntArrayList()`
- **method** `new IntOpenHashSet()`
- **ctor** `log("Creating tag sets: Tag Set '%s' does not exist, but is being referenced as a tag", identifier)`
- **ctor** `next()`
- **ctor** `put(index, set)`
- **ctor** `requireNonNull(set)`
- **ctor** `requireNonNull(set)`
- **ctor** `requireNonNull(set)`
- **ctor** `requireNonNull(set)`
- **method** `public TagSetLookupTable(@Nonnull Map<String, T> tagSetMap, @Nonnull Object2IntMap<String> tagSetIndexMap, @Nonnull Object2IntMap<String> tagIndexMap)`

