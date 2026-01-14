# server/npc/role/support/StateSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/StateSupport.java`

## Types

### class `StateSupport`

```java
public class StateSupport
```

#### Fields

- `Int2ObjectMap<IntSet> busyStates`  
  _final_
- `IntSet busySubStates`
- `Int2IntMap componentLocalStateMachines`  
  _protected_
- `String contextualInteraction`
- `String> contextualInteractions`
- `String defaultSubState`
- `int defaultSubStateIndex`
- `EntityGroup entityGroupComponent`
- `return false`
- `return false`
- `return false`
- `return false`
- `Ref<EntityStore> flockReference`
- `boolean hasComponent`
- `int i`
- `int i`
- `int index`
- `Set<Ref<EntityStore>> interactablePlayers`  
  _protected_
- `Set<Ref<EntityStore>> interactedPlayers`  
  _protected_
- `Ref<EntityStore> interactionIterationTarget`  
  _protected_
- `Iterator<Ref<EntityStore>> it`
- `BitSet localStateMachineAutoResetStates`  
  _protected_
- `int maxIndex`
- `Store<EntityStore> memberStore`
- `HashSet<String> missingStates`  
  _final_
- `boolean needClearOnce`  
  _protected_
- `boolean needsHint`
- `int NO_STATE`  
  _final_
- `NPCEntity> NPC_COMPONENT_TYPE`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `int oldState`
- `Player playerComponent`
- `PlayerSettings playerSettingsComponent`
- `Ref<EntityStore> ref`
- `boolean ret`
- `return ret`
- `int startState`  
  _final_
- `int startSubState`  
  _final_
- `int state`  
  _protected_
- `int state`
- `StateMappingHelper stateHelper`  
  _final_
- `int stateIndex`
- `StateTransitionController stateTransitionController`  
  _final_
- `int subState`  
  _protected_
- `int subStateIndex`
- `int subStateIndex`
- `int subStateIndex`
- `ComponentUpdate update`
- `EntityTrackerSystems.EntityViewer viewerComponent`
- `boolean wasInteractable`

#### Methods / Constructors

- **method** `void activate()`  
  _public_
- **ctor** `add(i)`
- **ctor** `add(playerReference)`
- **ctor** `add(playerReference)`
- **method** `void addContextualInteraction(@Nonnull Ref<EntityStore> playerRef, @Nonnull String context)`  
  _public_
- **method** `void addInteraction(@Nonnull Player player)`  
  _public_
- **method** `void appendStateName(@Nonnull StringBuilder builder)`  
  _public_
- **ctor** `clear()`
- **method** `new ComponentUpdate()`
- **method** `boolean consumeInteraction(@Nonnull Ref<EntityStore> playerReference)`  
  _public_
- **ctor** `contains(playerReference)`
- **ctor** `equals(context)`
- **method** `void flockSetState(Ref<EntityStore> ref, @Nonnull String state, @Nullable String subState, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `for(int i = 0; i <= maxIndex; i++)`
- **ctor** `for(Iterator<Ref<EntityStore>> it = this.interactablePlayers.iterator()`
- **ctor** `for(int i = this.localStateMachineAutoResetStates.nextSetBit(0)`
- **ctor** `get(componentIndex)`
- **ctor** `get(this.state)`
- **ctor** `get(playerReference)`
- **ctor** `getBusyStates()`
- **ctor** `getComponent(member, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentLocalStateMachines()`
- **ctor** `getComponentType()`
- **ctor** `getDefaultSubState()`
- **ctor** `getDefaultSubState()`
- **ctor** `getFlockReference(ref, componentAccessor)`
- **method** `Ref<EntityStore> getInteractionIterationTarget()`  
  _public_
- **ctor** `getLocalStateMachineAutoResetStates()`
- **ctor** `getStartStateIndex()`
- **ctor** `getStartSubStateIndex()`
- **method** `StateMappingHelper getStateHelper()`  
  _public_
- **ctor** `getStateIndex(state)`
- **method** `int getStateIndex()`  
  _public_
- **ctor** `getStateIndex(state)`
- **ctor** `getStateMappingHelper()`
- **method** `String getStateName()`  
  _public_
- **method** `return getStateName(this.state, this.subState)`
- **method** `String getStateName(int state, int subState)`  
  _public_
- **ctor** `getStateName(state)`
- **ctor** `getStateTransitionController(support)`
- **method** `StateTransitionController getStateTransitionController()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getSubStateIndex(stateIndex, subState)`
- **method** `int getSubStateIndex()`  
  _public_
- **ctor** `getSubStateIndex(index, subState)`
- **ctor** `getSubStateIndex(this.state, subState)`
- **method** `boolean hasContextualInteraction(@Nonnull Ref<EntityStore> playerReference, @Nonnull String context)`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(this.busyStates != null)`
- **ctor** `if(this.interactablePlayers != null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(index >= 0)`
- **ctor** `if(subStateIndex >= 0)`
- **ctor** `if(i == Integer.MAX_VALUE)`
- **ctor** `if(flockReference == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `if(interactable)`
- **ctor** `if(interactable)`
- **ctor** `if(showPrompt)`
- **ctor** `if(interactable)`
- **ctor** `if(!hasComponent)`
- **ctor** `if(needsHint)`
- **ctor** `if(viewerComponent == null)`
- **method** `new IllegalArgumentException("Querying for a component index that doesn't exist")`
- **ctor** `initiateStateTransition(oldState, state)`
- **method** `boolean inState(int state)`  
  _public_
- **method** `boolean inState(int state, int subState)`  
  _public_
- **method** `boolean inState(String state, String subState)`  
  _public_
- **method** `boolean inSubState(int subState)`  
  _public_
- **method** `boolean isComponentInState(int componentIndex, int targetState)`  
  _public_
- **method** `boolean isInBusyState()`  
  _public_
- **method** `boolean isRunningTransitionActions()`  
  _public_
- **ctor** `next()`
- **method** `boolean pollNeedClearOnce()`  
  _public_
- **method** `void postRoleBuilt(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **ctor** `put(componentIndex, targetState)`
- **ctor** `put(i, 0)`
- **ctor** `put(playerRef, context)`
- **ctor** `queueUpdate(entityRef, update)`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `remove(playerReference)`
- **ctor** `remove(playerReference)`
- **ctor** `remove(playerReference)`
- **method** `void resetLocalStateMachines()`  
  _public_
- **ctor** `return(this.state == state)`
- **ctor** `return(this.subState == subState)`
- **ctor** `return(state == targetState)`
- **method** `boolean runTransitionActions(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `runTransitionActions(ref, role, dt, store)`
- **ctor** `sendInteractionHintToPlayer(entityRef, playerReference, hint, store)`
- **method** `void sendInteractionHintToPlayer(@Nonnull Ref<EntityStore> entityRef, @Nonnull Ref<EntityStore> playerReference, @Nonnull String hint, @Nonnull Store<EntityStore> store)`  
  _private_
- **method** `void setComponentState(int componentIndex, int targetState)`  
  _public_
- **method** `void setInteractable(@Nonnull Ref<EntityStore> playerReference, boolean interactable)`  
  _public_
- **method** `void setInteractable(@Nonnull Ref<EntityStore> entityRef, @Nonnull Ref<EntityStore> playerReference, boolean interactable, @Nullable String hint, boolean showPrompt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void setInteractionIterationTarget(@Nullable Ref<EntityStore> playerReference)`  
  _public_
- **method** `void setState(int state, int subState, boolean clearOnce, boolean skipTransition)`  
  _public_
- **method** `void setState(@Nonnull Ref<EntityStore> ref, @Nonnull String state, @Nullable String subState, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setState(index, subStateIndex, true, false)`
- **ctor** `setState(this.state, subStateIndex, true, true)`
- **ctor** `setState(this.startState, this.startSubState, true, true)`
- **method** `void setSubState(String subState)`  
  _public_
- **method** `public StateSupport(@Nonnull BuilderRole builder, @Nonnull BuilderSupport support)`
- **method** `void update(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean willInteractWith(@Nonnull Ref<EntityStore> playerReference)`  
  _public_

