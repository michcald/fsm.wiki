The model consists in the base classes for creating a FSM (FSM, states and transitions). No restrictions are applied at this step, every is allowed, this means that no validation check is performed yet.

```php
use Michcald\Fsm\Model\Fsm;
use Michcald\Fsm\Model\State;
use Michcald\Fsm\Model\Transition;
use Michcald\Fsm\Model\Interfaces\StateInterface;

$fsm = new Fsm('my_fsm');

$fsm
    ->setStates(array(
        // new State($stateName, $isInitial = false, $isFinal = false)
        new State('s1', true), // initial state
        new State('s2'),
        new State('s3'),
        new State('s4', false, true), // final state
    ))
    ->setTransitions(array(
        // new Transition($transitionName, $fromStateName, $toStateName)
        new Transition('t1', 's1', 's2'),
        new Transition('t2', 's1', 's3'),
        new Transition('t3', 's3', 's1'),
        new Transition('t4', 's2', 's4'),
    ))
;
```

You can also add new states/transitions using the methods `addState($state)` and `addTransition($transition)`.