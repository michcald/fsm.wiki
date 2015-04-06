This component is really important as it is in charge of validating the FSM schema.

### Asserts

The default validator itself does not validate anything, but is a container of asserts. 

Every Assert class is supposed to validate a specific assert for the FSM.

The validator task is to go through all of the asserts and validate them (e.g. if the FSM can have a single initial state).

The library provides some basic asserts that you can use, but you can create your owns, as long as they implement the following interface:

```php
use Michcald\Fsm\Validator\Assert\AssertInterface;
```

It's a good idea to create at least one new exception type for every Assert class.


```php
// $fsm variable as defined above

use Michcald\Fsm\Validator\FsmValidator;
use Michcald\Fsm\Validator\Assert;

// instanciating the validator
$validator = new FsmValidator();

// adding asserts to the validator
$validator
    ->addAssert(new Assert\OneInitialStateAssert())
    ->addAssert(new Assert\NoDuplicateStatesAssert())
    ->addAssert(new Assert\NoDuplicateTransitionNamesAssert())
    ->addAssert(new Assert\NoTransitionWithUndefinedStatesAssert())
;

// adding an invalid transition
$fsm->addTransition(new FsmTransition('t1', 's1', 's2'));

try {
    $validator->validate($fsm);
    printf('FSM <%s> is valid%s', $fsm->getName(), PHP_EOL);
} catch (\Exception $e) {
    printf('FSM <%s> is NOT valid%s', $fsm->getName(), PHP_EOL);
}
```

You can easily create your own assert. Here is an example that does not allow the initial state to be a final state at the same time:

```php
namespace Michcald\Fsm\Validator\Assert;

use Michcald\Fsm\Validator\Assert\AssertInterface;
use Michcald\Fsm\Model\Interfaces\FsmInterface;
use Michcald\Fsm\Exception\Validator\Assert as Exception;

class InitialStateCannotBeAlsoFinalAssert implements AssertInterface
{
    public function validate(FsmInterface $fsm)
    {
        $count = 0;
        foreach ($fsm->getStates() as $state) {
            if ($state->getIsInitial() && $state->getIsFinal()) {
                throw new Exception\InitialStateCannotBeAlsoFinalException($fsm, $state);
            }
        }
    }
}
```

### NFA and DFA Asserts

You can find two extra composite asserts for validating an FSM as a NFA or DFA. These asserts are actually using other asserts.

#### DFA

You can use the assert `\Michcald\Fsm\Validator\Assert\DfaAssert` which uses the following asserts:

* `\Michcald\Fsm\Validator\Assert\NoDuplicateStatesAssert`
* `\Michcald\Fsm\Validator\Assert\NoDuplicateTransitionNamesAssert`
* `\Michcald\Fsm\Validator\Assert\NoTransitionWithUndefinedStatesAssert`
* `\Michcald\Fsm\Validator\Assert\OneInitialStateAssert`

#### NFA

You can use the assert `\Michcald\Fsm\Validator\Assert\NfaAssert` which uses the following asserts:

* `\Michcald\Fsm\Validator\Assert\NoDuplicateStatesAssert`
* `\Michcald\Fsm\Validator\Assert\NoDuplicateTransitionNamesAssert`
* `\Michcald\Fsm\Validator\Assert\NoTransitionWithUndefinedStatesAssert`
* `\Michcald\Fsm\Validator\Assert\AtLeastOneInitialStateAssert`
