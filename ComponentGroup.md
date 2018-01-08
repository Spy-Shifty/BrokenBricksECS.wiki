## Description

Represents a group of entities with a specific set of components. Components are held in type specific lists. An enity belongs to the group in the lists. Groups are updated automatically.
ComponentGroups are used in ComponentSystems, among others.

```csharp
using UnityEngine;
using ECS;

public class MySystem : ComponentSystem {
    ComponentArray<TransformComponent> transformArray;
    ComponentArray<AnimatorComponent> animatorArray;

    public override void OnStart(){
        var group = new ComponentGroup(EntityManager, typeof(TransformComponent), typeof(AnimatorComponent));
        transformArray = group.GetComponent<TransformComponent>();
        animatorArray = group.GetComponent<AnimatorComponent>();      
    }

    public override void OnUpdate(){
        var group = new ComponentGroup(EntityManager, typeof(TransformComponent), typeof(AnimatorComponent));
        ComponentArray<TransformComponent> transformArray = group.GetComponent<TransformComponent>();
        ComponentArray<AnimatorComponent> animatorArray = group.GetComponent<AnimatorComponent>();
        for (int i = 0; i < transformArray.Length; i++) {
            Transform transform = transformArray[i].transform;
            Animator animator = animatorArray[i].animator;
        }
    }
}
```

## Constructors
|ComponentGroup | Creates a new group of given component types|

## Public Methods
|GetComponent | Returns the ComponentArry of the specific component type|

## Events
### OnEntityAdded 
Will be fired if an Entity was added to the group
|SubscribeOnEntityAdded | Subscribe eventlistener to OnEntityAdded event|
|UnsubscribeOnEntityAdded | Unsubscribe eventlistener from OnEntityAdded event|

### OnEntityRemoving 
Will be fired if an Entity will be removed from the group
|SubscribeOnEntityRemoving | Subscribe eventlistener to OnEntityRemoving event|
|UnsubscribeOnEntityRemoving | Unsubscribe eventlistener from OnEntityRemoving event|

### OnEntityRemoving 
Will be fired if an Entity was removed from the group
|SubscribeOnEntityRemoved | Subscribe eventlistener to OnEntityRemoved event|
|UnsubscribeOnEntityRemoved | Unsubscribe eventlistener from OnEntityRemoved event|
