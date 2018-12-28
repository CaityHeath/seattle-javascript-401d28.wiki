## Event Emitters
Are objects that periodically emit events. When those events are emitted listener objects are called on. When the event emitter emits an event all of the functions attached to that specific event are called at the same time (synchronously).  

consider the following: 
```javascript

const EE = require('events');
const events = new EE();

console.log('in the app');

events.on('wakeup', wakeMeUp);
events.emit('wakeup', {time: '6am'});

function wakeMeUp(payload){
  console.log('i am awaake');
  console.log({payload});
}

```

In this example the console will display the 'I am awaake' string and payload is going to be set to `{time: '6:am'}`. 

### Switching to Asynch mode
* `setImmediate()`
* `process.nextTick()`


##  Event Driven Development vs. other ______ Driven Developments
* EDD 
      * style/pattern
              - ISSUES: if an event isn’t heard what do we do?
                      —> require that I get heard. 

* TDD Test Driven Development 
            * “Unit testing” - does this function always work the way I expect
            * “Integration Testing” - Does my module work with other modules?
            * “Acceptance Testing” - Does the app work as intended?

* BDD Behavior Driven Development
* ATDD Acceptance Test Driven Development 