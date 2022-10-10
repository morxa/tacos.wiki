TACoS has a C++ API, which can be used by library consumers, as well as a protobuf interface, mainly intended as text input format.

* [C++ API](CPP-API)
* [Protobuf Interface](Protobuf)

## TACoS main binary
The main binary `tacos` reads a plant and a specification from [protobuf txt](Protobuf) files, runs the search, and creates a controller. It can also optionally visualize the search graph and the resulting controller, and debug the search interactively.

You need to specify at least the following:
1. the input timed automaton (the plant) as a proto file
2. the specification of undesired behavior as a proto file
3. the actions that are under control of the controller

For the plant and the specification, see the [Protobuf documentation](Protobuf) for details how to write the proto files. The controllable actions are directly given on the command line. Assuming the plant file is `examples/railroad/plant.pbtxt` and the specification is `examples/railroad/spec.pbtxt`, you can synthesize a controller as follows:
```
./build/src/app/tacos -p examples/railroad/plant.pbtxt -s examples/railroad/spec.pbtxt -c start_open -c finish_open -c start_close -c finish_close
```

To run the search on the railroad problem and visualize both the controller and the resulting controller, run:
```
./build/src/app/tacos -p examples/railroad/plant.pbtxt -s examples/railroad/spec.pbtxt -c start_open -c finish_open -c start_close -c finish_close --visualize-controller railroad_controller.png --hide-controller-labels --visualize-search-tree railroad_search.png
```

### Interactive debugging
To debug the search interactively, run:
```
./build/src/app/tacos -p examples/railroad/plant.pbtxt -s examples/railroad/spec.pbtxt -c start_open -c finish_open -c start_close -c finish_close --visualize-search-tree railroad_debug.pdf -d
```
This will first complete the search and then allow you to selectively unfold the search tree, while updating `railroad_debug.pdf` on every iteration. The tool will guide you through the debugging process.