The following tutorial is based on the example of the railroad system.

## Creation of TAs

A timed automaton (TA) in TACOS is a templated six-tuple consisting of 

* a set of locations,
* an alphabet (a set of actions),
* a single initial location,
* a set of final locations,
* a set of clocks, and
* a set of transitions.

We use two template-types to define the set of actions on transitions and atomic propositions (APs), which label locations. As clocks in timed automata are always running and the set of clocks is global (i.e., all locations consider the same set of clocks), only a set of APs is required to create a location. A location labeled with "INITIAL" (using `std::string` as the type for APs) is created by

`auto loc1{"INITIAL"};`

## Creation of MTL-formulas

## Synthesizing a controller