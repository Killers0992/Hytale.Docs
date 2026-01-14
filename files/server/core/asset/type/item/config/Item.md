# server/core/asset/type/item/config/Item.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/Item.java`

## Types

### class `Item`

```java
public class Item implements JsonAssetWithMap<String, DefaultAssetMap<String, Item>>, NetworkSerializable<ItemBase> /* */
```

#### Fields

- `String animation`  
  _protected_
- `ItemArmor armor`  
  _protected_
- `Item>> ASSET_STORE`
- `return ASSET_STORE`
- `String blockId`  
  _protected_
- `BlockSelectorToolData blockSelectorToolData`  
  _protected_
- `String> blockToState`
- `BuilderToolData builderToolData`  
  _protected_
- `ItemBase cached`
- `return cached`
- `SoftReference<ItemBase> cachedPacket`  
  _transient_
- `String[] categories`  
  _protected_
- `boolean clipsGeometry`  
  _protected_
- `Item> CODEC`
- `Item> CODEC_BUILDER`
- `ItemAppearanceCondition[] conditions`
- `boolean consumable`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `UnarmedInteractions defaultUnarmedInteractions`
- `String descriptionTranslation`
- `return descriptionTranslation`
- `int[] displayEntityStatsHUD`  
  _protected_
- `boolean dropOnDeath`  
  _protected_
- `String droppedItemAnimation`  
  _protected_
- `double durabilityLossOnHit`  
  _protected_
- `IntSet expandedTagIndexes`
- `UnarmedInteractions fallbackInteractions`
- `ModelParticle[] firstPersonParticles`  
  _protected_
- `double fuelQuality`  
  _protected_
- `ItemGlider glider`  
  _protected_
- `boolean hasBlockType`  
  _protected_
- `int i`
- `int i`
- `int i`
- `String icon`  
  _protected_
- `AssetIconProperties iconProperties`  
  _protected_
- `String id`  
  _protected_
- `String id`
- `InteractionConfiguration interactionConfig`  
  _protected_
- `String> interactions`
- `String> interactions`
- `Object2IntOpenHashMap<InteractionType> interactionsIntMap`
- `String> interactionVars`
- `Object2IntOpenHashMap<String> interactionVarsIntMap`
- `ItemAppearanceCondition[]> itemAppearanceConditions`
- `ItemEntityConfig itemEntityConfig`  
  _protected_
- `int itemLevel`  
  _protected_
- `ItemQuality itemQuality`
- `ItemQuality> itemQualityAssetMap`
- `String itemSoundSetId`  
  _protected_
- `int itemSoundSetIndex`  
  _transient_
- `ItemStackContainerConfig itemStackContainerConfig`  
  _protected_
- `ColorLight light`  
  _protected_
- `ItemAppearanceCondition[]> map`
- `double maxDurability`  
  _protected_
- `int maxStack`  
  _protected_
- `String model`  
  _protected_
- `String nameTranslation`
- `return nameTranslation`
- `CraftingRecipe newRecipe`
- `return null`
- `String> object2ObjectOpenHashMap`
- `ItemBase packet`
- `return packet`
- `ModelParticle[] particles`  
  _protected_
- `String playerAnimationsId`  
  _protected_
- `PortalKey portalKey`  
  _protected_
- `MaterialQuantity primaryOutput`
- `ItemAppearanceCondition[] protocolConditions`
- `ItemPullbackConfig pullbackConfig`  
  _protected_
- `String qualityId`  
  _protected_
- `int qualityIndex`  
  _protected_
- `String[] rawDisplayEntityStatsHUD`  
  _protected_
- `CraftingRecipe recipe`
- `CraftingRecipe recipeToGenerate`  
  _protected_
- `boolean renderDeployablePreview`  
  _protected_
- `ItemResourceType[] resourceTypes`  
  _protected_
- `String reticleId`  
  _protected_
- `int reticleIndex`  
  _protected_
- `float scale`  
  _protected_
- `String set`  
  _protected_
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_
- `String> stateToBlock`
- `String texture`  
  _protected_
- `ItemTool tool`  
  _protected_
- `ModelTrail[] trails`  
  _protected_
- `ItemTranslationProperties translationProperties`  
  _protected_
- `UnarmedInteractions> unarmedInteractionsAssetMap`
- `Item UNKNOWN`  
  _final_
- `String UNKNOWN_TEXTURE`  
  _final_
- `boolean usePlayerAnimations`  
  _protected_
- `ItemUtility utility`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `boolean variant`  
  _protected_
- `ItemWeapon weapon`  
  _protected_

#### Methods / Constructors

- **ctor** `add()`
- **ctor** `add(this.recipeToGenerate)`
- **ctor** `afterDecode(Item::processConfig)`
- **ctor** `build()`
- **method** `void collectRecipesToGenerate(Collection<CraftingRecipe> recipes)`  
  _public_
- **method** `new CraftingRecipe(recipe)`
- **method** `boolean dropsOnDeath()`  
  _public_
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `for(int i = 0; i < this.firstPersonParticles.length; i++)`
- **ctor** `for(int i = 0; i < conditions.length; i++)`
- **ctor** `generateIdFromItemRecipe(this, 0)`
- **ctor** `get()`
- **method** `ItemArmor getArmor()`  
  _public_
- **ctor** `getAsset(id)`
- **ctor** `getAsset("Empty")`
- **ctor** `getAsset(this.qualityIndex)`
- **method** `Item> getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Item>> getAssetStore()`
- **ctor** `getAssetStore(Item.class)`
- **method** `String getBlockId()`  
  _public_
- **method** `BlockSelectorToolData getBlockSelectorToolData()`  
  _public_
- **method** `BuilderToolData getBuilderToolData()`  
  _public_
- **method** `String[] getCategories()`  
  _public_
- **method** `boolean getClipsGeometry()`  
  _public_
- **method** `AssetExtraInfo.Data getData()`  
  _public_
- **ctor** `getDescription()`
- **method** `String getDescriptionTranslationKey()`  
  _public_
- **method** `int[] getDisplayEntityStatsHUD()`  
  _public_
- **method** `String getDroppedItemAnimation()`  
  _public_
- **method** `double getDurabilityLossOnHit()`  
  _public_
- **ctor** `getExpandedTagIndexes()`
- **method** `double getFuelQuality()`  
  _public_
- **method** `ItemGlider getGlider()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `AssetIconProperties getIconProperties()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.soundEventId)`
- **ctor** `getIndex(this.itemSoundSetId)`
- **ctor** `getIndexOrDefault(this.blockId, 1)`
- **ctor** `getIndexOrDefault(this.reticleId, 0)`
- **ctor** `getIndexOrDefault(this.qualityId, 0)`
- **method** `InteractionConfiguration getInteractionConfig()`  
  _public_
- **method** `String> getInteractions()`
- **method** `String> getInteractionVars()`
- **method** `ItemEntityConfig getItemEntityConfig()`  
  _public_
- **ctor** `getItemEntityConfig()`
- **method** `Item getItemForState(String state)`  
  _public_
- **method** `String getItemIdForState(String state)`  
  _public_
- **ctor** `getItemIdForState(state)`
- **method** `int getItemLevel()`  
  _public_
- **method** `int getItemSoundSetIndex()`  
  _public_
- **method** `ItemStackContainerConfig getItemStackContainerConfig()`  
  _public_
- **method** `ColorLight getLight()`  
  _public_
- **ctor** `getMaxDurability()`
- **method** `double getMaxDurability()`  
  _public_
- **method** `int getMaxStack()`  
  _public_
- **method** `String getModel()`  
  _public_
- **ctor** `getName()`
- **method** `String getPlayerAnimationsId()`  
  _public_
- **method** `PortalKey getPortalKey()`  
  _public_
- **method** `ItemPullbackConfig getPullbackConfig()`  
  _public_
- **method** `int getQualityIndex()`  
  _public_
- **method** `boolean getRenderDeployablePreview()`  
  _public_
- **method** `ItemResourceType[] getResourceTypes()`  
  _public_
- **method** `String getReticleId()`  
  _public_
- **method** `float getScale()`  
  _public_
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **method** `String getStateForItem(@Nonnull Item item)`  
  _public_
- **method** `String getStateForItem(String key)`  
  _public_
- **method** `String getTexture()`  
  _public_
- **method** `ItemTool getTool()`  
  _public_
- **method** `String getTranslationKey()`  
  _public_
- **method** `ItemTranslationProperties getTranslationProperties()`  
  _public_
- **method** `boolean getUsePlayerAnimations()`  
  _public_
- **method** `ItemUtility getUtility()`  
  _public_
- **ctor** `getValue()`
- **method** `ItemWeapon getWeapon()`  
  _public_
- **method** `boolean hasBlockType()`  
  _public_
- **method** `boolean hasRecipesToGenerate()`  
  _public_
- **ctor** `if(this.blockId != null)`
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **ctor** `if(this.firstPersonParticles != null && this.firstPersonParticles.length > 0)`
- **ctor** `if(this.itemAppearanceConditions != null)`
- **ctor** `if(this.data != null)`
- **ctor** `if(this.translationProperties != null)`
- **ctor** `if(nameTranslation != null)`
- **ctor** `if(this.translationProperties != null)`
- **ctor** `if(descriptionTranslation != null)`
- **ctor** `if(this.recipeToGenerate != null)`
- **ctor** `if(this.maxStack == -1)`
- **ctor** `if(this.tool != null || this.weapon != null || this.armor != null || this.builderToolData != null || this.blockSelectorToolData != null)`
- **ctor** `if(this.reticleId != null)`
- **ctor** `if(this.qualityId != null)`
- **ctor** `if(this.itemEntityConfig == null && itemQuality != null)`
- **ctor** `if(this.itemEntityConfig == null)`
- **ctor** `if(this.blockId != null)`
- **ctor** `if(this.interactionConfig == null)`
- **ctor** `if(this.weapon != null)`
- **ctor** `if(this.soundEventId != null)`
- **ctor** `if(this.stateToBlock != null)`
- **ctor** `if(this.recipeToGenerate != null)`
- **ctor** `if(newRecipe.outputs == null || newRecipe.outputs.length == 0)`
- **method** `new IllegalArgumentException("Block Id Can't be 0")`
- **method** `boolean isConsumable()`  
  _public_
- **method** `boolean isState()`  
  _public_
- **method** `boolean isVariant()`  
  _public_
- **method** `public Item(String id)`
- **method** `public Item(@Nonnull Item other)`
- **method** `protected Item()`
- **method** `new ItemBase()`
- **method** `new MaterialQuantity(this.id, null, null, newRecipe.primaryOutputQuantity, null)`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `void processConfig()`  
  _protected_
- **ctor** `resolveEntityStats(this.rawDisplayEntityStatsHUD)`
- **ctor** `return(this.blockId != null)`
- **ctor** `return(this.recipeToGenerate != null)`
- **ctor** `toIntArray()`
- **method** `ItemBase toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `unmodifiableMap(interactions)`

