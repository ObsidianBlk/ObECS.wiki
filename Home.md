#_ObsidianBlk's Entity-Component-System_ (*ObECS*)#

A very simple Javascript Entity Component System which does it's best to stay out of the developer's way. The library contains some very minimal tools for the creation of entity objects, system classes that do work with entities, and a world object which tracks entities and dispatches events.

###What are Entities?###
In the _ObECS_ library, entities are plain objects whos single requirement is they contain an "id" property set to a unique string value.

Example of the bare minimum required by _ObECS_ to identify an object as an entity:

    var entity = {
      id:"Entity1"
    };`

Entity objects can have any number of other properties (from here out referred to as Components) that contain data used for the entitys' various roles within the application.


###How to use the Library###

First, you need a System in which to work with entities. _ObECS_ has an extendable base Class called System which can easily be extended to create new Systems.

    var MySystem = ObECS.System.extend({
      /*
      * Constructor function.
      *
      * @param world A ObECS.World object that [optionally] can be passed into System classes. This gives
      *    them access to the Event and Entity Factory within ObECS.
      */
      init:function(world){
        // The _super() method allows access to THIS function's parent version. _super() calls a
        // different parent function depending on the function in which it's called.
        this._super(world, [
          "assign_entity":"onAssignEntity"
        ]);
        // The second argument in the above function allows for quickly assigning the onAssignEntity()
        // method of this class to the "assign_entity" event that the ObECS.World object triggers when
        // it's given a new entity.
    
        this._entity = []; // A container to store all entities assigned to this system.
      },
    
      /*
      * Handler for the "assign_entity" event.
      *
      * @param event_name The name of the event that triggered this handler.
      * @param entity     The data sent by the event... assumed to be an entity object for this handler.
      */
      onAssignEntity:function(event_name, entity){
        // First, we define that we, indeed, have an entity.
        if (typeof(entity) === 'object' && typeof(entity.id) !== 'undefined'){
          // Then we check to see if it's an entity THIS System cares about...
          if (typeof(entity.value) === 'number'){
            // Store the entity.
            this._entity.push(entity);
            // NOTE: We should also check to confirm we don't already have this entity, but for this
            // example, we'll assume it's unique.
          }
        }
      },
    
      addToValue:function(amount){
        for (var i=0; i < this.entity.length; i++){
          this.entity[i].value += amount;
        }
      }
    });

Now that we have a System defined, we can get everything rolling...

    // Create the world object. This object contains the event system and an entity factory (explained 
    //later)
    var world = new ObECS.World();
    
    // Create the system we just defined.
    var mysys = new MySystem(world);
    // More than one system can by created... in fact, that'll most likely be required, but we only need
    // one in this simple example.
    
    // Now, let's create some entities...
    var e1 = {
      id:"Entity1",
      value:0
    };
    
    var e2 = {
      id:"Entity2",
      value:5
    };
    
    var e3 = {
      id:"Entity3",
      my_value:42
    };
    
    // Adding our entities to the world.
    // Systems that listen for the "assign_entity" event will all be notified of these entities.
    world.assignEntity(e1);
    world.assignEntity(e2);
    world.assignEntity(e3);
    
    // Call our system's addToValue() function.
    for (var i=0; i < 10; i++){
      mysys.addToValue(i+1);
    }
    
    // Finally, let's see what happens...
    console.log(e1);
    console.log(e2);
    console.log(e3);

After the above code executes, your Javascript console should display...

    {id:"Entity1", value:55}
    {id:"Entity2", value:60}
    {id:"Entity3", my_value:42}

Nothing happens to the third entity because our system was only looking for entities with a "value" component. Because the third entity only had a "my_value" component, it was not tracked by the system.


###Event Dispatcher###

_ObECS_ has a very simple event dispatcher. The event dispatcher is accessible through the World object.

    var world = new ObECS.World();
    var event_dispatcher = world.event(); // This returns the event dispatcher.

The dispatcher really only has three functions...
'listen()', 'unlisten()', and 'signal()'

Example of listening for events:
    // Defining our handler
    // This handler will assume the second argument returned by the event dispatcher is a number that
    // we can pass to our System class we defined in the last section.
    function onAddValue(event_name, value){
      mysys.addToValue(value);
    }

    // Set the handler as a callback for the "add_to_value" event
    world.event().listen("add_to_value", onAddValue);

    // Actually signal the event, passing in a value of 10
    world.event().signal("add_to_value", 10);

The above changes slightly if the callback is a property of a class or object. Let's assume we defined the above function `onAddValue()` within the `MySystem` class. As such, within the `MySystem.init()` the following would need to be added...

    var MySystem = ObECS.System.extend({
      init:function(world){
        this._super(world, [
          "assign_entity":"onAssignEntity"
        ]);
        this._entity = [];

        // Notice we pass 'this' as the last argument. This is required to call functions of 
        // objects/classes as callbacks.
        world.event().listen("add_to_value", onAddValue, this);
      },

      ...

      onAddValue:function(event_name, value){
        this.addToValue(value);
      }
    });

In the case of System-derived classes, the above can be achieved by changing the `_super()` call in the `init()` function like follows:
    
    ...
    this._super(world, [
      "assign_entity":"onAssignEntity",
      "add_to_value":"onAddValue"
    ]);
    ...

This is a built in mechanism of the System base-class. If you're developing a System object that does not derive from the System base class, then you would need to use the first method.