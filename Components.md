The library works with these main components:

## The Accessor

The model component just defines the FSM's schema but it does not include any logic to change the state of a Stateful Entity.

In order to execute transitions you need to use the Accessor component. 

Every FSM requires at least one Accessor.

The Accessor class requires:
* the FSM object
* the validator object
* the Stateful class name
* the Stateful class property that will contain the value of the current state. The class must provide the proper setter/getter `set{PropertyName}($value)` and `get{PropertyName}()`.

The Accessor is in charge of:

* using the validator to validate the FSM schema before every operation
* initializing the state of your Stateful entity
* change the state of your Stateful entity executing a transition

Getting back to the Stateful Entity:

```php
namespace Whatever\Entity;

use Michcald\Fsm\Stateful\StatefulInterface;

class Document implements StatefulInterface
{
    private $state;

    public function setState($state)
    {
        $this->state = $state;

        return $this;
    }

    public function getState()
    {
        return $this->state;
    }
}
```

We then create the accessor object and move the Stateful entity across transitions.

```php
use Michcald\Fsm\Accessor\FsmAccessor;
use Michcald\Fsm\Validator\FsmValidator;

// $fsm variable as defined above

$accessor = new DirectAccessor(
    $fsm,                         // the FSM
    new FsmValidator(),           // the FSM validator
    '\Whatever\Entity\Document',  // the class name
    'state'                       // the class property (this implies that the class has defined the methods setState() and getState())
);

$doc = new \Whatever\Entity\Document();

// initializing the entry point (every FSM must have one initial state)
$accessor->setInitialState($doc);

if ($accessor->isInitialState($doc)) {
  printf('The object is in the INITIAL state%s', PHP_EOL);
}

$accessor->doTransition($doc, 't1');
$accessor->doTransition($doc, 't4');

if ($accessor->isFinalState($doc)) {
  printf('The object has reached a FINAL state%s', PHP_EOL);
}
```