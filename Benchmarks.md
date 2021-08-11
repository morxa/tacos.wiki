# Benchmarks

## Building the benchmarks

Enable the cmake option `BUILD_BENCHMARKS` and build with optimization enabled:
```
$ cmake -B build_benchmark -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBUILD_BENCHMARKS=ON
$ cmake --build build_benchmark -j`nproc` --target tacos_benchmark
```

## Running the benchmarks
Afterwards, run the benchmarks:

```
./build_benchmark/test/tacos_benchmark
```

You can also run only a specific selection of benchmarks. To list all available benchmarks, run:
```
./build_benchmark/test/tacos_benchmark --benchmark_list_tests=true
```

## Naming scheme

All benchmark names follow a certain naming scheme (depending on the scenario and the heuristic(s)):
```

# Single heuristic
BM_Railroad/single_heuristic/0/
^           ^                ^ The selected heuristic (0: BFS, 1: DFS, 2: canonical word, 3: env, 4: time, 5: random)
^           ^ Use a single heuristic
^ The scenario

# Weighted heuristic
BM_ConveyorBelt/weighted/4/2/1/
                         ^ ^ ^ Weight of the time heuristic
                         ^ ^ Weight of the env heuristic
                         ^ Weight of the canonical word heuristic

# Scaled Railroad
BM_Railroad/scaled/4/2/0/
                   ^   ^ Distance before the third railroad crossing
                   ^ ^ Distance before the second railroad crossing
                   ^ Distance before the first railroad crossing
```

## Results

Created by running
```
$ tacos_benchmark --benchmark_repetitions=5 --benchmark_out_format=csv --benchmark_out=benchmark.csv --benchmark_counters_tabular=true
```
