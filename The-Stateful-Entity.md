We define a *Stateful Entity* as a particular class in your business domain that has a property which value can change depending by a given FSM schema.

For Doctrine users this will be a normal Doctrine entity having a property of any type.

The *Stateful Entity* MUST implement the following interface:

```php
use Michcald\Fsm\Stateful\StatefulInterface;

class Document implements StatefulInterface
{
    // this property will contain the current state of the entity
    private $state;
}
```

### Multiple FMSs for the same Stateful Entity

Sometimes you can find yourself in a situation where your *Stateful Entity* might have more than one states related to different FSMs. In this case just add a new property and specify it when instanciating the accessor for the proper FSM (see below).