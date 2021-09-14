TACoS supports protobuf as input and output format (both binary and pbtxt) for automata and formulas. This page explains TACoS' protocol format.

## Timed Automata
See [ta.proto](https://github.com/morxa/tacos/blob/main/src/automata/ta.proto) for the full specification and [railroad/plant.pbtxt](https://github.com/morxa/tacos/blob/main/examples/railroad/plant.pbtxt) for a full example.

The timed automata protobuf format is specified in the `tacos.automata.ta.proto` package.

### Locations

Locations are specified as repeated strings.
```protobuf
automata {
  locations: "OPEN"
  locations: "CLOSING"
  locations: "CLOSED"
  locations: "OPENING"
  final_locations: "CLOSED"
  final_locations: "OPEN"
  initial_location: "OPEN"
}
```
This creates an automaton with four locations, of which `OPEN` and `CLOSED` are final locations, and `OPEN` is the initial location.

### Alphabet

The alphabet of an automaton also needs to be explicitly specified with the repeated string `alphabet`, e.g.:
```protobuf
  alphabet: "start_close"
  alphabet: "finish_close"
  alphabet: "start_open"
  alphabet: "finish_open"
```

### Clocks

Clocks are specified as repeated strings, e.g.:
```protobuf
  clocks: "c1"
  clocks: "c2"
```

### Transitions

Transitions are sub-messages of timed automata and consist of a `source`, a `target`, a `symbol`, repeated `clock_constraints`, and repeated `clock_resets`, where
* `source` and `target` are strings that must match a location of the TA
* `symbol` is a string that is part of the alphabet
* `clock_resets` is a repeated string, specifying a subset of the automaton's clocks
* `clock_constraints` is a repeated [`ClockConstraint`](#clock-constraints) message
```protobuf
  transitions {
    source: "CLOSING"
    target: "CLOSED"
    symbol: "finish_close"
    clock_constraints { clock: "c1" operand: EQUAL_TO comparand: 2 }
    clock_resets: "c1"
    clock_resets: "c2"
  }
```

#### Clock Constraints
A clock constraint consists of
* a clock name as string
* an operand, which is an enum and must be one of `LESS`, `LESS_EQUAL`, `EQUAL_TO`, `GREATER_EQUAL`, or `GREATER`.
* a comparand of type `uint32`
As an example,
```
clock_constraints { clock: "c1" operand: LESS_EQUAL comparand: 2 }
```
specifies to the constraint `c1 <= 2`.

### Product Automata
A `ProductAutomaton` is simply a message that contains repeated `automata` of type `TimedAutomaton`. Note that the `tacos` main binary expects a product automaton, therefore you can simply put multiple automata in the plant specification:
```protobuf
automata {
  locations: "OPEN"
  locations: "CLOSING"
  locations: "CLOSED"
  locations: "OPENING"
  ...
}
automata {
  locations: "FAR"
  locations: "NEAR"
  locations: "IN"
  locations: "BEHIND"
  ...
}
```
This is the product of two automata with four locations each (transitions are omitted, see [railroad/plant.pbtxt](https://github.com/morxa/tacos/blob/main/examples/railroad/plant.pbtxt) for a full example).

## MTL
See [mtl.proto](https://github.com/morxa/tacos/blob/main/src/mtl/mtl.proto) for the full specification and [railroad/spec.pbtxt](https://github.com/morxa/tacos/blob/main/examples/railroad/spec.pbtxt) for a full example.

