## Description


Represents a group of entities with a specific set of components. Components are held in type specific lists. An enity belongs to the group in the lists. Groups are updated automatically.
ComponentGroups are used in ComponentSystems, among others.

## Constructors
ComponentGroup | Creates a new group of given component types

## Public Methods
GetComponent | Returns the ComponentArry of the specific component type

## Events
### OnEntityAdded 
Will be fired if an Entity was added to the group
SubscribeOnEntityAdded | Subscribe eventlistener to OnEntityAdded event
UnsubscribeOnEntityAdded | Unsubscribe eventlistener from OnEntityAdded event

### OnEntityRemoving 
Will be fired if an Entity will be removed from the group
SubscribeOnEntityRemoving | Subscribe eventlistener to OnEntityRemoving event
UnsubscribeOnEntityRemoving | Unsubscribe eventlistener from OnEntityRemoving event

### OnEntityRemoving 
Will be fired if an Entity was removed from the group
SubscribeOnEntityRemoved | Subscribe eventlistener to OnEntityRemoved event
UnsubscribeOnEntityRemoved | Unsubscribe eventlistener from OnEntityRemoved event
