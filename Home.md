# FSM

A [Finite State Machine](http://en.wikipedia.org/wiki/Finite-state_machine) (FSM) implementation for PHP.

You can use this library for creating:
* [DFA](http://en.wikipedia.org/wiki/Deterministic_finite_automaton) - Deterministic Finite Automaton
* [NFA](http://en.wikipedia.org/wiki/Nondeterministic_finite_automaton) - Nondeterministic Finite Automaton

[Installation](Installation)

[Components](Components)

## Customization

You can easily customize every single components:

* the models
  * the FSM class - implementing `Michcald\Fsm\Model\Interfaces\FsmInterface`
  * the State class - implementing `Michcald\Fsm\Model\Interfaces\StateInterface`
  * the Transition class - implementing `Michcald\Fsm\Model\Interfaces\TransitionInterface`
* the accessor - implementing `Michcald\Fsm\Accessor\AccessorInterface`
* the validator - implementing `Michcald\Fsm\Validator\ValidatorInterface`
* the asserts - implementing `Michcald\Fsm\Validator\Assert\AssertInterface`

## Examples

You can find working examples in the `examples` folder.

