# server/npc/NPCPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/NPCPlugin.java`

## Types

### class `NPCPlugin`

```java
public class NPCPlugin extends JavaPlugin
```

#### Fields

- `BuilderFactory<ActionList> actionListFactory`
- `List<AssetPack> assetPacks`
- `AttitudeGroup> assets`
- `ItemAttitudeGroup> assets`
- `AStarNodePoolProviderSimple> aStarNodePoolProviderSimpleResourceType`
- `int attitudeGroupCount`
- `int attitudeGroupCount`
- `AttitudeMap attitudeMap`  
  _private_
- `boolean autoReload`  
  _protected_
- `boolean autoReload`  
  _private_
- `BeaconSupport> beaconSupportComponentType`
- `Lock benchmarkLock`  
  _protected_
- `Blackboard> blackboardResourceType`
- `ItemAttitudeMap.Builder builder`
- `AttitudeMap.Builder builder`
- `BuilderInfo builder`
- `List<BuilderDescriptor> builderDescriptors`  
  _protected_
- `BuilderInfo builderInfo`
- `BuilderInfo builderInfo`
- `BuilderInfo builderInfo`
- `return builderInfo`
- `BuilderInfo builderInfo`
- `BuilderManager builderManager`  
  _final_
- `BuilderCodec<NPCConfig> CODEC`  
  _final_
- `CombatViewSystems.CombatData> combatDataComponentType`
- `CombatViewSystems.CombatDataPool> combatDataPoolResourceType`
- `Config<NPCConfig> config`  
  _final_
- `NPCConfig config`
- `NPCConfig config`
- `DisplayNameComponent displayNameComponent`
- `Int2ObjectMap<TimeDistributionRecorder> distribution`
- `Int2ObjectMap<SensorSupportBenchmark> distribution`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `EventRegistry eventRegistry`
- `BuilderFactory<T> factory`
- `String FACTORY_CLASS_ACTION`  
  _static_
- `String FACTORY_CLASS_ACTION_LIST`  
  _static_
- `String FACTORY_CLASS_BODY_MOTION`  
  _static_
- `String FACTORY_CLASS_HEAD_MOTION`  
  _static_
- `String FACTORY_CLASS_INSTRUCTION`  
  _static_
- `String FACTORY_CLASS_ROLE`  
  _static_
- `String FACTORY_CLASS_SENSOR`  
  _static_
- `String FACTORY_CLASS_TRANSIENT_PATH`  
  _static_
- `FailedSpawnComponent> failedSpawnComponentType`
- `return false`
- `return false`
- `FlockAsset flockDefinition`
- `boolean generateDescriptors`  
  _private_
- `boolean generateDescriptorsFile`  
  _private_
- `Holder<EntityStore> holder`
- `Schema.HytaleMetadata hytale`
  
    /*.json"), null);
  /*
- `int i`
- `boolean includeTests`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `NPCGroup> indexedAssetMap`
- `NPCPlugin instance`  
  _static_
- `return instance`
- `BuilderFactory<Instruction> instructionFactory`
- `ItemAttitudeMap itemAttitudeMap`  
  _private_
- `AttitudeGroup> loadedAssets`
- `ItemAttitudeGroup> loadedAssets`
- `BalanceAsset> loadedAssets`
- `ModelAsset> loadedModelAssets`
- `boolean loadSucceeded`
- `boolean logFailingTestErrors`  
  _protected_
- `boolean logFailingTestErrors`  
  _private_
- `int maxBlackboardBlockCountPerType`  
  _protected_
- `int maxBlackboardBlockType`  
  _private_
- `BuilderFactory<MotionController> motionControllerFactory`
- `MotionController>> motionControllerMapFactory`
- `NewSpawnStartTickingSystem.QueueResource> newSpawnStartTickingQueueResourceType`
- `NPCBlockEventSupport> npcBlockEventSupportComponentType`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `NPCEntityEventSupport> npcEntityEventSupportComponentType`
- `NPCEntity> npcPair`
- `Ref<EntityStore> npcRef`
- `EntityStore>> npcSpatialResource`
- `NPCRunTestsCommand.NPCTestData> npcTestDataComponentType`
- `return null`
- `return null`
- `return null`
- `return null`
- `Vector3f NULL_ROTATION`  
  _final_
- `Path path`
- `AtomicInteger pathChangeRevision`  
  _protected_
- `PlayerBlockEventSupport> playerBlockEventSupportComponentType`
- `PlayerEntityEventSupport> playerEntityEventSupportComponentType`
- `Set<Dependency<EntityStore>> postBehaviourDependency`
- `String[] presetCoverageTestNPCs`  
  _protected_
- `String[] presetCoverageTestNPCs`  
  _private_
- `short PRIORITY_LOAD_NPC`  
  _final_
- `short PRIORITY_SPAWN_VALIDATION`  
  _final_
- `Ref<EntityStore> ref`
- `BuilderFactory<RelativeWaypointDefinition> relativeWaypointFactory`
- `Set<String> removedAssets`
- `Role role`
- `return role`
- `String ROLE_ASSETS_PATH`  
  _static_
- `RoleChangeSystem.RoleChangeQueue> roleChangeQueueResourceType`
- `BuilderFactory<Role> roleFactory`
- `int roleIndex`
- `String roleName`
- `Int2ObjectMap<SensorSupportBenchmark> roleSensorSupportDistribution`  
  _protected_
- `SensorSupportBenchmark roleSensorSupportDistributionAll`  
  _protected_
- `Int2ObjectMap<TimeDistributionRecorder> roleTickDistribution`  
  _protected_
- `TimeDistributionRecorder roleTickDistributionAll`  
  _protected_
- `Schema schema`
- `StdScope scope`
- `SortBufferProviderResource> sortBufferProviderResourceResourceType`
- `long start`
- `StateEvaluator> stateEvaluatorComponentType`
- `StepComponent> stepComponentType`
- `Object2IntOpenHashMap<String> tagSetIndexMap`
- `return this`
- `Timers> timersComponentType`
- `BuilderFactory<TransientPathDefinition> transientPathFactory`
- `return true`
- `return true`
- `boolean validateAssets`
- `boolean validateBuilder`  
  _protected_
- `boolean validateBuilder`  
  _private_
- `ValueStore> valueStoreComponentType`
- `BuilderFactory<BuilderValueToParameterMapping.ValueToParameterMapping> valueToParameterMappingFactory`
- `BuilderFactory<WeightedAction> weightedActionFactory`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `accept(npcComponent, holder, store)`
- **ctor** `accept(npcComponent, ref, store)`
- **ctor** `accept(distribution)`
- **ctor** `accept(distribution)`
- **ctor** `add(name, builder)`
- **ctor** `add("Generic", com.hypixel.hytale.server.npc.role.builders.BuilderRole::new)`
- **ctor** `add("Abstract", com.hypixel.hytale.server.npc.role.builders.BuilderRoleAbstract::new)`
- **ctor** `add("Variant", com.hypixel.hytale.server.npc.role.builders.BuilderRoleVariant::new)`
- **ctor** `add("Walk", com.hypixel.hytale.server.npc.movement.controllers.builders.BuilderMotionControllerWalk::new)`
- **ctor** `add("Fly", com.hypixel.hytale.server.npc.movement.controllers.builders.BuilderMotionControllerFly::new)`
- **ctor** `add("Dive", com.hypixel.hytale.server.npc.movement.controllers.builders.BuilderMotionControllerDive::new)`
- **ctor** `add("Random", com.hypixel.hytale.server.npc.instructions.builders.BuilderInstructionRandomized::new)`
- **ctor** `add("Reference", com.hypixel.hytale.server.npc.instructions.builders.BuilderInstructionReference::new)`
- **ctor** `addCategory(FACTORY_CLASS_ROLE, Role.class)`
- **ctor** `addCategory(FACTORY_CLASS_BODY_MOTION, BodyMotion.class)`
- **ctor** `addCategory(FACTORY_CLASS_HEAD_MOTION, HeadMotion.class)`
- **ctor** `addCategory(FACTORY_CLASS_ACTION, Action.class)`
- **ctor** `addCategory(FACTORY_CLASS_SENSOR, Sensor.class)`
- **ctor** `addCategory(FACTORY_CLASS_INSTRUCTION, Instruction.class)`
- **ctor** `addCategory(FACTORY_CLASS_TRANSIENT_PATH, TransientPathDefinition.class)`
- **ctor** `addCategory(FACTORY_CLASS_ACTION_LIST, ActionList.class)`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `addSchema("NPCRole.json", schema)`
- **method** `new AtomicInteger(0)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build(builderSupport)`
- **ctor** `build()`
- **ctor** `Builder()`
- **ctor** `Builder()`
- **method** `new BuilderFactory(Role.class, "Type")`
- **method** `new BuilderFactory(MotionController.class, "Type")`
- **method** `new BuilderFactory(BuilderMotionControllerMapUtil.CLASS_REFERENCE, "Type", com.hypixel.hytale.server.npc.movement.controllers.builders.BuilderMotionControllerMap::new)`
- **method** `new BuilderFactory(ActionList.class, "Type", com.hypixel.hytale.server.npc.instructions.builders.BuilderActionList::new)`
- **method** `new BuilderFactory(Instruction.class, "Type", com.hypixel.hytale.server.npc.instructions.builders.BuilderInstruction::new)`
- **method** `new BuilderFactory(TransientPathDefinition.class, "Type", com.hypixel.hytale.server.npc.path.builders.BuilderTransientPathDefinition::new)`
- **method** `new BuilderFactory(RelativeWaypointDefinition.class, "Type", com.hypixel.hytale.server.npc.path.builders.BuilderRelativeWaypointDefinition::new)`
- **method** `new BuilderFactory(WeightedAction.class, "Type", com.hypixel.hytale.server.npc.corecomponents.builders.BuilderWeightedAction::new)`
- **method** `new BuilderFactory(BuilderValueToParameterMapping.ValueToParameterMapping.class, "Type", BuilderValueToParameterMapping::new)`
- **method** `new BuilderManager()`
- **method** `Role buildRole(@Nonnull Builder<Role> roleBuilder, @Nonnull BuilderInfo builderInfo, @Nonnull BuilderSupport builderSupport, int roleIndex)`  
  _static_
- **ctor** `catch(RuntimeException e)`
- **ctor** `catch(Throwable e)`
- **ctor** `collectEntityList(getNanos, maxEntityDistanceSorted, maxEntityDistance, maxEntityDistanceAvoidance, numEntities)`
- **ctor** `collectEntityList(getNanos, maxEntityDistanceSorted, maxEntityDistance, maxEntityDistanceAvoidance, numEntities)`
- **ctor** `collectFriendlyBlockingTest(cacheHit)`
- **ctor** `collectFriendlyBlockingTest(cacheHit)`
- **ctor** `collectInverseLosTest(cacheHit)`
- **ctor** `collectInverseLosTest(cacheHit)`
- **ctor** `collectLosTest(cacheHit, time)`
- **ctor** `collectLosTest(cacheHit, time)`
- **ctor** `collectPlayerList(getNanos, maxPlayerDistanceSorted, maxPlayerDistance, maxPlayerDistanceAvoidance, numPlayers)`
- **ctor** `collectPlayerList(getNanos, maxPlayerDistanceSorted, maxPlayerDistance, maxPlayerDistanceAvoidance, numPlayers)`
- **method** `void collectRoleTick(int roleIndex, long nanos)`  
  _public_
- **method** `void collectSensorSupportEntityList(int roleIndex, long getNanos, double maxEntityDistanceSorted, double maxEntityDistance, double maxEntityDistanceAvoidance, int numEntities)`  
  _public_
- **method** `void collectSensorSupportFriendlyBlockingTest(int roleIndex, boolean cacheHit)`  
  _public_
- **method** `void collectSensorSupportInverseLosTest(int roleIndex, boolean cacheHit)`  
  _public_
- **method** `void collectSensorSupportLosTest(int roleIndex, boolean cacheHit, long time)`  
  _public_
- **method** `void collectSensorSupportPlayerList(int roleIndex, long getNanos, double maxPlayerDistanceSorted, double maxPlayerDistance, double maxPlayerDistanceAvoidance, int numPlayers)`  
  _public_
- **method** `void collectSensorSupportTickDone(int roleIndex)`  
  _public_
- **ctor** `createScope()`
- **ctor** `failed(validateAssets, "failed to validate npc's")`
- **ctor** `first()`
- **ctor** `for(int i = 0; i < assetPacks.size()`
- **method** `void forceValidation(int builderIndex)`  
  _public_
- **ctor** `forceValidation(builderIndex)`
- **ctor** `generateDescriptors()`
- **method** `void generateDescriptors()`  
  _protected_
- **ctor** `generateDescriptors()`
- **method** `NPCPlugin get()`  
  _static_
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getAndIncrement()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetPacks()`
- **method** `AStarNodePoolProviderSimple> getAStarNodePoolProviderSimpleResourceType()`
- **ctor** `getAttitudeGroupCount()`
- **ctor** `getAttitudeGroupCount()`
- **method** `AttitudeMap getAttitudeMap()`  
  _public_
- **method** `BeaconSupport> getBeaconSupportComponentType()`
- **method** `Blackboard> getBlackboardResourceType()`
- **method** `BuilderInfo getBuilderInfo(Builder<?> builder)`  
  _public_
- **ctor** `getBuilderInfo(builder)`
- **ctor** `getBuilderInfo(builder)`
- **method** `BuilderManager getBuilderManager()`  
  _public_
- **ctor** `getCachedBuilderInfo(roleIndex, Role.class)`
- **method** `CombatViewSystems.CombatData> getCombatDataComponentType()`
- **method** `CombatViewSystems.CombatDataPool> getCombatDataPoolResourceType()`
- **ctor** `getComponentType()`
- **ctor** `getEntityStoreRegistry()`
- **ctor** `getEventRegistry()`
- **method** `FailedSpawnComponent> getFailedSpawnComponentType()`
- **ctor** `getIndex(npcType)`
- **ctor** `getIndex(id)`
- **ctor** `getIndex(id)`
- **ctor** `getIndex(id)`
- **ctor** `getIndex(id)`
- **ctor** `getIndex(name)`
- **method** `int getIndex(String builderName)`  
  _public_
- **ctor** `getIndex(builderName)`
- **method** `ItemAttitudeMap getItemAttitudeMap()`  
  _public_
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedAssets()`
- **ctor** `getLoadedAssets()`
- **method** `int getMaxBlackboardBlockCountPerType()`  
  _public_
- **ctor** `getMaxBlackboardBlockType()`
- **method** `int getMaxBlackboardBlockType()`  
  _public_
- **method** `String getName(int builderIndex)`  
  _public_
- **ctor** `getName(roleIndex)`
- **method** `NewSpawnStartTickingSystem.QueueResource> getNewSpawnStartTickingQueueResourceType()`
- **method** `NPCBlockEventSupport> getNpcBlockEventSupportComponentType()`
- **method** `NPCEntityEventSupport> getNpcEntityEventSupportComponentType()`
- **method** `EntityStore>> getNpcSpatialResource()`
- **method** `NPCRunTestsCommand.NPCTestData> getNpcTestDataComponentType()`
- **method** `int getPathChangeRevision()`  
  _public_
- **method** `PlayerBlockEventSupport> getPlayerBlockEventSupportComponentType()`
- **method** `PlayerEntityEventSupport> getPlayerEntityEventSupportComponentType()`
- **ctor** `getPresetCoverageTestNPCs()`
- **method** `String[] getPresetCoverageTestNPCs()`  
  _public_
- **method** `String[] getPresetCoverageTestNPCs()`  
  _public_
- **ctor** `getRemovedAssets()`
- **method** `BuilderInfo getRoleBuilderInfo(int roleIndex)`  
  _public_
- **method** `RoleChangeSystem.RoleChangeQueue> getRoleChangeQueueResourceType()`
- **method** `List<String> getRoleTemplateNames(boolean spawnableOnly)`  
  _public_
- **method** `SortBufferProviderResource> getSortBufferProviderResourceResourceType()`
- **method** `StateEvaluator> getStateEvaluatorComponentType()`
- **method** `StepComponent> getStepComponentType()`
- **method** `Timers> getTimersComponentType()`
- **method** `ValueStore> getValueStoreComponentType()`
- **ctor** `has(Options.VALIDATE_ASSETS)`
- **method** `boolean hasRoleName(String roleName)`  
  _public_
- **ctor** `if(!loadSucceeded)`
- **ctor** `if(npcPair != null)`
- **ctor** `if(this.attitudeMap == null)`
- **ctor** `if(index >= attitudeGroupCount)`
- **ctor** `if(this.itemAttitudeMap == null)`
- **ctor** `if(index >= attitudeGroupCount)`
- **ctor** `if(builder == null)`
- **ctor** `if(rotation == null)`
- **ctor** `if(roleName == null)`
- **ctor** `if(spawnModel != null)`
- **ctor** `if(ref == null)`
- **ctor** `if(this.validateBuilder)`
- **ctor** `if(this.roleTickDistribution != null)`
- **ctor** `if(this.roleSensorSupportDistribution != null)`
- **ctor** `if(this.roleSensorSupportDistribution != null)`
- **ctor** `if(this.roleSensorSupportDistribution != null)`
- **ctor** `if(this.roleSensorSupportDistribution != null)`
- **ctor** `if(this.roleSensorSupportDistribution != null)`
- **ctor** `if(this.roleSensorSupportDistribution != null)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **method** `new IllegalArgumentException("Unknown key! " + name)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `isAutoReload()`
- **method** `boolean isAutoReload()`  
  _public_
- **method** `boolean isBenchmarking()`  
  _protected_
- **method** `boolean isBenchmarkingRole()`  
  _public_
- **method** `boolean isBenchmarkingSensorSupport()`  
  _public_
- **method** `boolean isGenerateDescriptors()`  
  _public_
- **method** `boolean isGenerateDescriptorsFile()`  
  _public_
- **ctor** `isLogFailingTestErrors()`
- **method** `boolean isLogFailingTestErrors()`  
  _public_
- **method** `boolean isLogFailingTestErrors()`  
  _public_
- **ctor** `isValidateBuilder()`
- **method** `boolean isValidateBuilder()`  
  _public_
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `log("Loading NPC assets phase...")`
- **ctor** `log("Unable to spawn entity with invalid role index: %s!", roleIndex)`
- **ctor** `log("===== Generating descriptors for NPC!")`
- **ctor** `log("===== Saving descriptors for NPC!")`
- **ctor** `log("Saved NPC descriptors to: %s", path)`
- **ctor** `lookupName(builderIndex)`
- **ctor** `nanoTime()`
- **ctor** `newHolder()`
- **method** `new NPCEntity()`
- **method** `public NPCEntityRegenerateStatsSystem()`
- **method** `public NPCPlugin(@Nonnull JavaPluginInit init)`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `of(ref, npcComponent)`
- **ctor** `of("npc_descriptors.json", new String[0])`
- **method** `void onAttitudeGroupsLoaded(@Nonnull LoadedAssetsEvent<String, AttitudeGroup, AssetMap<String, AttitudeGroup>> event)`  
  _protected_
- **method** `void onAttitudeGroupsRemoved(RemovedAssetsEvent<String, AttitudeGroup, AssetMap<String, AttitudeGroup>> event)`  
  _protected_
- **method** `void onBalanceAssetsChanged(@Nonnull LoadedAssetsEvent<String, BalanceAsset, DefaultAssetMap<String, BalanceAsset>> event)`  
  _static_
- **method** `void onBalanceAssetsRemoved(@Nonnull RemovedAssetsEvent<String, BalanceAsset, DefaultAssetMap<String, BalanceAsset>> event)`  
  _static_
- **method** `void onItemAttitudeGroupsLoaded(@Nonnull LoadedAssetsEvent<String, ItemAttitudeGroup, AssetMap<String, ItemAttitudeGroup>> event)`  
  _protected_
- **method** `void onItemAttitudeGroupsRemoved(RemovedAssetsEvent<String, ItemAttitudeGroup, AssetMap<String, ItemAttitudeGroup>> event)`  
  _protected_
- **method** `void onModelsChanged(@Nonnull LoadedAssetsEvent<String, ModelAsset, DefaultAssetMap<String, ModelAsset>> event)`  
  _protected_
- **method** `void onNPCGroupsLoaded(LoadedAssetsEvent<String, NPCGroup, AssetMap<String, NPCGroup>> event)`  
  _protected_
- **method** `void onNPCGroupsRemoved(RemovedAssetsEvent<String, NPCGroup, AssetMap<String, NPCGroup>> event)`  
  _protected_
- **method** `void onNPCsLoaded(AllNPCsLoadedEvent event)`  
  _protected_
- **method** `void onPathChange(WorldPathChangedEvent event)`  
  _protected_
- **method** `void onSchemaGenerate(@Nonnull GenerateSchemaEvent event)`  
  _public_
- **ctor** `postRoleBuilt(builderSupport)`
- **method** `BuilderInfo prepareRoleBuilderInfo(int roleIndex)`  
  _public_
- **ctor** `put(name, index)`
- **ctor** `put(-1, this.roleTickDistributionAll)`
- **ctor** `put(-1, this.roleSensorSupportDistributionAll)`
- **ctor** `putAttitudeGroups()`
- **ctor** `putAttitudeGroups()`
- **ctor** `putAttitudeGroups()`
- **ctor** `putAttitudeGroups()`
- **method** `void putAttitudeGroups()`  
  _private_
- **ctor** `putItemAttitudeGroups()`
- **ctor** `putItemAttitudeGroups()`
- **ctor** `putItemAttitudeGroups()`
- **method** `void putItemAttitudeGroups()`  
  _private_
- **ctor** `putNPCGroups()`
- **ctor** `putNPCGroups()`
- **ctor** `putNPCGroups()`
- **method** `void putNPCGroups()`  
  _private_
- **ctor** `recordNanos(nanos)`
- **ctor** `recordNanos(nanos)`
- **method** `new ReentrantLock()`
- **ctor** `register(LoadedAssetsEvent.class, ModelAsset.class, this::onModelsChanged)`
- **ctor** `register(LoadedAssetsEvent.class, NPCGroup.class, this::onNPCGroupsLoaded)`
- **ctor** `register(RemovedAssetsEvent.class, NPCGroup.class, this::onNPCGroupsRemoved)`
- **ctor** `register(LoadedAssetsEvent.class, AttitudeGroup.class, this::onAttitudeGroupsLoaded)`
- **ctor** `register(RemovedAssetsEvent.class, AttitudeGroup.class, this::onAttitudeGroupsRemoved)`
- **ctor** `register(LoadedAssetsEvent.class, ItemAttitudeGroup.class, this::onItemAttitudeGroupsLoaded)`
- **ctor** `register(RemovedAssetsEvent.class, ItemAttitudeGroup.class, this::onItemAttitudeGroupsRemoved)`
- **ctor** `register(LoadedAssetsEvent.class, BalanceAsset.class, NPCPlugin::onBalanceAssetsChanged)`
- **ctor** `register(RemovedAssetsEvent.class, BalanceAsset.class, NPCPlugin::onBalanceAssetsRemoved)`
- **ctor** `register(WorldPathChangedEvent.class, this::onPathChange)`
- **ctor** `register(AllNPCsLoadedEvent.class, this::onNPCsLoaded)`
- **ctor** `register(GenerateSchemaEvent.class, this::onSchemaGenerate)`
- **ctor** `register("ContextualUseNPC", ContextualUseNPCInteraction.class, ContextualUseNPCInteraction.CODEC)`
- **ctor** `register("UseNPC", UseNPCInteraction.class, UseNPCInteraction.CODEC)`
- **ctor** `register("SpawnNPC", SpawnNPCInteraction.class, SpawnNPCInteraction.CODEC)`
- **ctor** `register("spawnMarkers", com.hypixel.hytale.server.migrations.RenameSpawnMarkerMigration::new)`
- **ctor** `registerComponent(CombatViewSystems.CombatData.class, com.hypixel.hytale.server.npc.blackboard.view.combat.CombatViewSystems.CombatData::new)`
- **ctor** `registerComponent(NPCRunTestsCommand.NPCTestData.class, com.hypixel.hytale.server.npc.commands.NPCRunTestsCommand.NPCTestData::new)`
- **ctor** `registerComponent(BeaconSupport.class, BeaconSupport::new)`
- **ctor** `registerComponent(NPCBlockEventSupport.class, NPCBlockEventSupport::new)`
- **ctor** `registerComponent(PlayerBlockEventSupport.class, PlayerBlockEventSupport::new)`
- **ctor** `registerComponent(NPCEntityEventSupport.class, NPCEntityEventSupport::new)`
- **ctor** `registerComponent(PlayerEntityEventSupport.class, PlayerEntityEventSupport::new)`
- **ctor** `registerComponent(FailedSpawnComponent.class, FailedSpawnComponent::new)`
- **ctor** `registerCoreComponentType("AimCharge", com.hypixel.hytale.server.npc.corecomponents.combat.builders.BuilderBodyMotionAimCharge::new)`
- **ctor** `registerCoreComponentType("Nothing", com.hypixel.hytale.server.npc.corecomponents.utility.builders.BuilderHeadMotionNothing::new)`
- **ctor** `registerCoreComponentType("SetStat", com.hypixel.hytale.server.npc.corecomponents.entity.builders.BuilderActionSetStat::new)`
- **ctor** `registerCoreComponentType("ValueProviderWrapper", com.hypixel.hytale.server.npc.corecomponents.utility.builders.BuilderSensorValueProviderWrapper::new)`
- **ctor** `registerCoreComponentType("InsideBlock", com.hypixel.hytale.server.npc.corecomponents.entity.filters.builders.BuilderEntityFilterInsideBlock::new)`
- **ctor** `registerCoreComponentType("Attitude", com.hypixel.hytale.server.npc.corecomponents.entity.prioritisers.builders.BuilderSensorEntityPrioritiserAttitude::new)`
- **method** `NPCPlugin registerCoreComponentType(String name, @Nonnull Supplier<Builder<T>> builder)`
- **ctor** `registerCoreFactories()`
- **method** `void registerCoreFactories()`  
  _protected_
- **ctor** `registerFactories(this.builderManager)`
- **ctor** `registerFactory(roleFactory)`
- **ctor** `registerFactory(motionControllerFactory)`
- **ctor** `registerFactory(motionControllerMapFactory)`
- **ctor** `registerFactory(actionListFactory)`
- **ctor** `registerFactory(instructionFactory)`
- **ctor** `registerFactory(transientPathFactory)`
- **ctor** `registerFactory(relativeWaypointFactory)`
- **ctor** `registerFactory(weightedActionFactory)`
- **ctor** `registerFactory(valueToParameterMappingFactory)`
- **ctor** `registerResource(Blackboard.class, Blackboard::new)`
- **ctor** `registerResource(CombatViewSystems.CombatDataPool.class, com.hypixel.hytale.server.npc.blackboard.view.combat.CombatViewSystems.CombatDataPool::new)`
- **ctor** `registerResource(RoleChangeSystem.RoleChangeQueue.class, com.hypixel.hytale.server.npc.systems.RoleChangeSystem.RoleChangeQueue::new)`
- **ctor** `registerResource(NewSpawnStartTickingSystem.QueueResource.class, com.hypixel.hytale.server.npc.systems.NewSpawnStartTickingSystem.QueueResource::new)`
- **ctor** `registerResource(SortBufferProviderResource.class, SortBufferProviderResource::new)`
- **ctor** `registerResource(AStarNodePoolProviderSimple.class, AStarNodePoolProviderSimple::new)`
- **method** `void reloadNPCsWithRole(int roleIndex)`  
  _static_
- **ctor** `requireNonNull(builderInfo, "Have builder but can't get builderInfo for it")`
- **ctor** `return(this.roleTickDistribution != null)`
- **ctor** `return(this.roleSensorSupportDistributionAll != null)`
- **ctor** `saveDescriptors()`
- **method** `void saveDescriptors()`  
  _protected_
- **ctor** `saveDescriptors(this.builderDescriptors, path)`
- **ctor** `saveLeashInformation(position, rotation)`
- **ctor** `second()`
- **method** `new SensorSupportBenchmark()`
- **ctor** `setAutoReload(this.autoReload)`
- **method** `void setBuilderInvalid(int builderIndex)`  
  _public_
- **ctor** `setNeedsReload()`
- **ctor** `setNeedsReload()`
- **ctor** `setNeedsReload()`
- **method** `void setRoleBuilderNeedsReload(Builder<?> builder)`  
  _public_
- **ctor** `setRoleIndex(roleIndex)`
- **ctor** `setRoleName(roleName)`
- **method** `void setup()`  
  _protected_
- **ctor** `setupNPCLoading()`
- **method** `void setupNPCLoading()`  
  _public_
- **method** `new SkipSentryException(e)`
- **method** `NPCEntity> spawnEntity(@Nonnull Store<EntityStore> store, int roleIndex, @Nonnull Vector3d position, Vector3f rotation, Model spawnModel, TriConsumer<NPCEntity, Ref<EntityStore>, Store<EntityStore>> postSpawn)`
- **method** `NPCEntity> spawnEntity(@Nonnull Store<EntityStore> store, int roleIndex, @Nonnull Vector3d position, @Nullable Vector3f rotation, @Nullable Model spawnModel, @Nullable TriConsumer<NPCEntity, Holder<EntityStore>, Store<EntityStore>> preAddToWorld, @Nullable TriConsumer<NPCEntity, Ref<EntityStore>, Store<EntityStore>> postSpawn)`
- **method** `INonPlayerCharacter> spawnNPC(@Nonnull Store<EntityStore> store, @Nonnull String npcType, @Nullable String groupType, @Nonnull Vector3d position, @Nonnull Vector3f rotation)`
- **method** `void start()`  
  _protected_
  
    /*.json"), null);
  /*
- **method** `boolean startRoleBenchmark(double seconds, @Nonnull Consumer<Int2ObjectMap<TimeDistributionRecorder>> onFinished)`  
  _public_
- **method** `boolean startSensorSupportBenchmark(double seconds, @Nonnull Consumer<Int2ObjectMap<SensorSupportBenchmark>> onFinished)`  
  _public_
- **ctor** `super(init)`
- **method** `boolean testAndValidateRole(@Nullable BuilderInfo builderInfo)`  
  _public_
- **ctor** `tickDone()`
- **ctor** `tickDone()`
- **method** `new TimeDistributionRecorder(0.01D, 1.0E-5D)`
- **ctor** `tryGetBuilderInfo(roleIndex)`
- **ctor** `tryGetBuilderInfo(builderIndex)`
- **method** `Builder<Role> tryGetCachedValidRole(int roleIndex)`  
  _public_
- **ctor** `tryGetCachedValidRole(roleIndex)`
- **ctor** `trySpawnFlock(npcRef, npcComponent, store, roleIndex, position, rotation, flockDefinition, null)`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `new UnsupportedOperationException("Not implemented")`
- **method** `new UnsupportedOperationException("Not implemented")`
- **method** `new UnsupportedOperationException("Not implemented")`
- **method** `new UnsupportedOperationException("Not implemented")`
- **ctor** `updateAttitudeGroup(index, group)`
- **ctor** `updateAttitudeGroup(index, group)`
- **ctor** `validateBuilder(builderInfo)`
- **method** `void validateSpawnableRole(String roleName)`  
  _public_
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`
- **ctor** `withConfig("NPCModule", NPCConfig.CODEC)`

### class `NPCConfig`

```java
static class NPCConfig
```

/*.json"), null);
/*

#### Fields

- `boolean autoReload`  
  _private_
- `BuilderCodec<NPCConfig> CODEC`  
  _final_
- `boolean generateDescriptors`  
  _private_
- `boolean generateDescriptorsFile`  
  _private_
- `boolean logFailingTestErrors`  
  _private_
- `int maxBlackboardBlockType`  
  _private_
- `String[] presetCoverageTestNPCs`  
  _private_
- `boolean validateBuilder`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getMaxBlackboardBlockType()`  
  _public_
- **method** `String[] getPresetCoverageTestNPCs()`  
  _public_
- **method** `boolean isAutoReload()`  
  _public_
- **method** `boolean isGenerateDescriptors()`  
  _public_
- **method** `boolean isGenerateDescriptorsFile()`  
  _public_
- **method** `boolean isLogFailingTestErrors()`  
  _public_
- **method** `boolean isValidateBuilder()`  
  _public_

### class `NPCEntityRegenerateStatsSystem`

```java
static class NPCEntityRegenerateStatsSystem extends EntityStatsSystems.Regenerate<NPCEntity>
```

#### Methods / Constructors

- **method** `public NPCEntityRegenerateStatsSystem()`

