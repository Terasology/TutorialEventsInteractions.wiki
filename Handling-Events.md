Events are handled in methods within systems, explained [here](https://github.com/PAndaContron/TutorialEntitySystem). These methods must follow a specific set of rules in order to receive events properly. The method must be public, non-static, and have a return type of `void`. In addition, it is good practice (although not technically required) to name event handling methods with `on` followed by a verb or action which they react to.

## Parameters

The parameters of the method largely define when it is activated. The name of each parameter is irrelevant; the only important part is the type.

The first parameter's type determines what event this method handles. It must be a valid event type, i.e. one that implements the `Event` interface. The value of this parameter when the method is called will be the event object that was sent, although events are mutable, so it may have been modified by other event handlers.

The second parameter must by an `EntityRef` and contains the entity which is receiving the event. This is the entity on which the `send` method was called.

The rest of the parameters (if present) are each components which must be on the entity receiving the event for this handler to be triggered. These parameters must all have component classes as types. Each parameter will automatically be filled in with the correct component from the entity. More information on components is available [here](https://github.com/PAndaContron/TutorialEntitySystem). These can be used both to filter the entities to handle events for and to automatically get the components from the entity.

## `@ReceiveEvent` Annotation

All event handlers must have the `@ReceiveEvent` annotation. This is what registers them as event handlers. Although the annotation can be used without parameters, it does have a few important ones.

### Priority

The `priority` value of the annotation determines what order the handlers will be called in if one event activates multiple handlers. The handlers are called in order from highest to lowest priority. Handlers with the same priority are not guaranteed to be called in any consistent order. There are also 5 constants in the `EventPriority` class which are typically used for this argument: `PRIORITY_TRIVIAL` (0), `PRIORITY_LOW` (50), `PRIORITY_NORMAL` (100), `PRIORITY_HIGH` (150), and `PRIORITY_CRITICAL` (200). If no value is provided, `priority` defaults to `PRIORITY_NORMAL`. Other values can be used as well for more precise ordering, although this is rarely necessary. Priority can be useful in many situations, such as making sure handlers that may cancel events run before other handlers that would otherwise use them.

### Components

The annotation also contains a `components` value which holds an array of component classes. These serve exactly the same purpose as the component parameters in the method, with the exception that filtering components this way doesn't automatically fill in any variables with the components' values. This can be used when you only need to make sure an entity has a component, but the data inside the component is irrelevant.