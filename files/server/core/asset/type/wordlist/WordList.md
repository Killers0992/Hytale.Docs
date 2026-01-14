# server/core/asset/type/wordlist/WordList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/wordlist/WordList.java`

## Types

### class `WordList`

```java
public class WordList implements JsonAssetWithMap<String, DefaultAssetMap<String, WordList>> /* */
```

#### Fields

- `WordList>> ASSET_STORE`
- `return ASSET_STORE`
- `List<String> available`
- `WordList> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `WordList EMPTY`  
  _final_
- `return EMPTY`
- `return EMPTY`
- `int i`
- `String id`  
  _protected_
- `String idLower`
- `return null`
- `return null`
- `ObjectArrayList<T> objectArrayList`
- `ObjectArrayList<String> objectArrayList`
- `String[] remappedTranslationKeys`
- `String translated`
- `String translationKey`
- `String[] translationKeys`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `WordList wordList`
- `return wordList`
- `String WORDLISTS_TRANSLATION_FILE`  
  _final_

#### Methods / Constructors

- **ctor** `add(elem)`
- **ctor** `add(translationKey)`
- **ctor** `build()`
- **ctor** `emptyList()`
- **ctor** `emptyList()`
- **ctor** `for(int i = 0; i < this.translationKeys.length; i++)`
- **ctor** `for(T elem : array)`
- **ctor** `for(String translationKey : translationKeys)`
- **ctor** `getAsset(assetKey)`
- **method** `WordList> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `WordList>> getAssetStore()`
- **ctor** `getAssetStore(WordList.class)`
- **method** `String getId()`  
  _public_
- **ctor** `getMessage("en-US", translationKey)`
- **ctor** `getMessage(language, translationKey)`
- **method** `WordList getWordList(@Nullable String assetKey)`  
  _static_
- **ctor** `if(this.translationKeys != null)`
- **method** `new ObjectArrayList(array.length)`
- **method** `new ObjectArrayList(translationKeys.length)`
- **method** `String pickDefaultLanguage(@Nonnull Random random, @Nonnull Set<String> alreadyUsedTranslated)`  
  _public_
- **ctor** `pickTranslationKey(random, alreadyUsedTranslated, "en-US")`
- **method** `String pickTranslationKey(@Nonnull Random random, @Nonnull Set<String> alreadyUsedTranslated, String languageForAlreadyUsed)`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **ctor** `toKeysListMinusTranslated(this.translationKeys, alreadyUsedTranslated, languageForAlreadyUsed)`
- **method** `List<String> toKeysListMinusTranslated(@Nullable String[] translationKeys, @Nonnull Set<String> alreadyUsedTranslated, String language)`  
  _static_
- **method** `List<T> toListMinusSet(@Nullable T[] array, @Nonnull Set<T> set)`
- **ctor** `toLowerCase()`
- **method** `String toString()`  
  _public_
- **method** `new WordList()`

