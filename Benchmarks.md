# Benchmarks

We ran [[Railroad|Case-Studies#Railroad]], [[Robot|Case-Studies#Robot]], and [[Conveyor Belt|Case-Studies#Conveyor-Belt]] with different settings.

## Building the benchmarks

Enable the cmake option `TACOS_BUILD_BENCHMARKS` and use a build type with optimization:
```
cmake -B build_benchmark -DCMAKE_BUILD_TYPE=RelWithDebInfo -DTACOS_BUILD_BENCHMARKS=ON
```

Build the benchmark binary:
```
cmake --build build_benchmark -j`nproc` --target tacos_benchmark
```

## Running the benchmarks
Afterwards, run the benchmarks:

```
./build_benchmark/test/tacos_benchmark
```

You can also run only a specific selection of benchmarks, e.g., to select the railroad benchmarks, run:
```
./build_benchmark/test/tacos_benchmark --benchmark_filter="BM_Railroad"
```

To list all available benchmarks, run:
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
tacos_benchmark --benchmark_repetitions=5 --benchmark_out_format=csv --benchmark_out=benchmark.csv --benchmark_counters_tabular=true
```

([Download csv](./benchmark.csv))

|name                                                         |iterations|real_time  |cpu_time   |time_unit|controller_size|plant_size|pruned_tree_size|tree_size|
|-------------------------------------------------------------|---------:|----------:|-----------|---------|---------------|----------|----------------|---------|
|BM_Robot/single_heuristic/0/real_time_mean                   |         5|3.78349e+09|1.33067e+08|ns       |45             |12        |1828.8          |3910.4   |
|BM_Robot/single_heuristic/0/real_time_median                 |         5|3.75281e+09|1.32338e+08|ns       |38             |12        |1774            |3880     |
|BM_Robot/single_heuristic/0/real_time_stddev                 |         5|1.12455e+08|7.51361e+06|ns       |11.7686        |0         |86.7623         |54.7476  |
|BM_Robot/single_heuristic/1/real_time_mean                   |         5|2.20238e+09|1.74754e+08|ns       |101.6          |12        |1419.6          |2776     |
|BM_Robot/single_heuristic/1/real_time_median                 |         5|2.45785e+09|1.4236e+08 |ns       |93             |12        |1642            |3175     |
|BM_Robot/single_heuristic/1/real_time_stddev                 |         5|7.52861e+08|5.93922e+07|ns       |29.3138        |0         |410.169         |738.195  |
|BM_Robot/single_heuristic/2/real_time_mean                   |         5|1.24666e+08|2.77944e+07|ns       |172.4          |60        |319             |2003.6   |
|BM_Robot/single_heuristic/2/real_time_median                 |         5|1.24657e+08|2.77743e+07|ns       |173            |60        |316             |2002     |
|BM_Robot/single_heuristic/2/real_time_stddev                 |         5|1.35248e+06|200872     |ns       |1.94936        |0         |16.0312         |44.5006  |
|BM_Robot/single_heuristic/3/real_time_mean                   |         5|1.44475e+08|2.84808e+07|ns       |175            |60        |371.6           |2095     |
|BM_Robot/single_heuristic/3/real_time_median                 |         5|1.42602e+08|2.82677e+07|ns       |175            |60        |354             |2022     |
|BM_Robot/single_heuristic/3/real_time_stddev                 |         5|9.42137e+06|784782     |ns       |2.73861        |0         |37.8589         |183.288  |
|BM_Robot/single_heuristic/4/real_time_mean                   |         5|3.87388e+09|1.81274e+08|ns       |67.6           |12        |2257.4          |4112.2   |
|BM_Robot/single_heuristic/4/real_time_median                 |         5|3.83088e+09|1.80623e+08|ns       |66             |12        |2271            |4114     |
|BM_Robot/single_heuristic/4/real_time_stddev                 |         5| 1.0355e+08|8.14674e+06|ns       |5.94138        |0         |79.93           |22.1517  |
|BM_Robot/single_heuristic/5/real_time_mean                   |         5|2.67457e+09|1.45126e+08|ns       |60.4           |12        |1514.4          |3201.6   |
|BM_Robot/single_heuristic/5/real_time_median                 |         5|  2.491e+09|1.39425e+08|ns       |65             |12        |1484            |3015     |
|BM_Robot/single_heuristic/5/real_time_stddev                 |         5|7.30673e+08|3.0197e+07 |ns       |25.4519        |0         |442.013         |648.653  |
|BM_Robot/single_heuristic_single_thread/0/real_time_mean     |         5| 1.5596e+10|1.55766e+10|ns       |72.8           |12        |1789.8          |3861.8   |
|BM_Robot/single_heuristic_single_thread/0/real_time_median   |         5|1.57019e+10|1.5682e+10 |ns       |71             |12        |1786            |3863     |
|BM_Robot/single_heuristic_single_thread/0/real_time_stddev   |         5|2.40848e+08|2.40692e+08|ns       |8.10555        |0         |7.19027         |3.56371  |
|BM_Robot/single_heuristic_single_thread/1/real_time_mean     |         5|9.20558e+09|9.19359e+09|ns       |112.6          |12        |1790.4          |2395     |
|BM_Robot/single_heuristic_single_thread/1/real_time_median   |         5|8.24154e+09|8.23057e+09|ns       |90             |12        |1585            |2117     |
|BM_Robot/single_heuristic_single_thread/1/real_time_stddev   |         5|3.89692e+09|3.89212e+09|ns       |44.0034        |0         |730.666         |920.457  |
|BM_Robot/single_heuristic_single_thread/2/real_time_mean     |         5|2.24828e+09|2.24503e+09|ns       |45.8           |12        |303.6           |1070.2   |
|BM_Robot/single_heuristic_single_thread/2/real_time_median   |         5|3.15313e+09|3.14877e+09|ns       |46             |12        |430             |1500     |
|BM_Robot/single_heuristic_single_thread/2/real_time_stddev   |         5|1.90646e+09|1.9037e+09 |ns       |29.2353        |0         |249.286         |840.153  |
|BM_Robot/single_heuristic_single_thread/3/real_time_mean     |         5|4.08416e+09|4.07853e+09|ns       |66.4           |12        |660.4           |1688     |
|BM_Robot/single_heuristic_single_thread/3/real_time_median   |         5|3.69235e+09|3.68711e+09|ns       |33             |12        |599             |1646     |
|BM_Robot/single_heuristic_single_thread/3/real_time_stddev   |         5|2.28734e+09|2.28422e+09|ns       |54.5142        |0         |387.746         |756.075  |
|BM_Robot/single_heuristic_single_thread/4/real_time_mean     |         5|1.51539e+10|1.51344e+10|ns       |65.2           |12        |2296.4          |4122.6   |
|BM_Robot/single_heuristic_single_thread/4/real_time_median   |         5|1.51019e+10|1.50827e+10|ns       |67             |12        |2293            |4121     |
|BM_Robot/single_heuristic_single_thread/4/real_time_stddev   |         5|4.50412e+08|4.50109e+08|ns       |4.43847        |0         |79.6605         |8.6487   |
|BM_Robot/single_heuristic_single_thread/5/real_time_mean     |         5|1.32022e+10|1.31855e+10|ns       |63             |12        |1827.2          |3709     |
|BM_Robot/single_heuristic_single_thread/5/real_time_median   |         5|1.24472e+10|1.24314e+10|ns       |55             |12        |1660            |3593     |
|BM_Robot/single_heuristic_single_thread/5/real_time_stddev   |         5| 2.5111e+09|2.50797e+09|ns       |16.14          |0         |455.138         |650.514  |
|BM_Robot/weighted_single_thread/16/4/1/real_time_mean        |         5|1.34123e+09|1.33949e+09|ns       |55.6           |24        |379             |1200.6   |
|BM_Robot/weighted_single_thread/16/4/1/real_time_median      |         5|2.86741e+08|2.86319e+08|ns       |66             |24        |144             |364      |
|BM_Robot/weighted_single_thread/16/4/1/real_time_stddev      |         5|1.45389e+09|1.45208e+09|ns       |19.9825        |0         |362.871         |1145.56  |
|BM_Robot/weighted/1/1/0/real_time_mean                       |         5|  1.363e+08|3.25351e+07|ns       |172            |60        |312             |1987.2   |
|BM_Robot/weighted/1/1/0/real_time_median                     |         5|1.36347e+08|3.2593e+07 |ns       |172            |60        |313             |1961     |
|BM_Robot/weighted/1/1/0/real_time_stddev                     |         5|1.76796e+06|262303     |ns       |1.58114        |0         |13.6015         |55.3913  |
|BM_Robot/weighted/2/1/0/real_time_mean                       |         5| 1.3314e+08|3.20083e+07|ns       |169.2          |60        |316.4           |1985.6   |
|BM_Robot/weighted/2/1/0/real_time_median                     |         5|1.32546e+08|3.18875e+07|ns       |170            |60        |317             |1961     |
|BM_Robot/weighted/2/1/0/real_time_stddev                     |         5|5.54718e+06|415718     |ns       |1.64317        |0         |15.3558         |89.1336  |
|BM_Robot/weighted/4/1/0/real_time_mean                       |         5|1.35787e+08|3.27447e+07|ns       |204.2          |72        |385.2           |2434.8   |
|BM_Robot/weighted/4/1/0/real_time_median                     |         5|1.35374e+08|3.27662e+07|ns       |205            |72        |385             |2426     |
|BM_Robot/weighted/4/1/0/real_time_stddev                     |         5| 2.6486e+06|748500     |ns       |1.09545        |0         |21.4523         |94.0622  |
|BM_Robot/weighted/8/1/0/real_time_mean                       |         5|1.33639e+08|3.27442e+07|ns       |207            |72        |378.6           |2369.2   |
|BM_Robot/weighted/8/1/0/real_time_median                     |         5|1.34347e+08|3.24816e+07|ns       |207            |72        |377             |2365     |
|BM_Robot/weighted/8/1/0/real_time_stddev                     |         5|4.69924e+06|1.16372e+06|ns       |3.24037        |0         |9.44987         |100.143  |
|BM_Robot/weighted/16/1/0/real_time_mean                      |         5|1.34432e+08|3.24629e+07|ns       |171.8          |60        |316.8           |1972.4   |
|BM_Robot/weighted/16/1/0/real_time_median                    |         5|1.35371e+08|3.24383e+07|ns       |171            |60        |310             |1992     |
|BM_Robot/weighted/16/1/0/real_time_stddev                    |         5|2.96266e+06|266490     |ns       |1.64317        |0         |18.8997         |52.2331  |
|BM_Robot/weighted/1/2/0/real_time_mean                       |         5|1.33913e+08|3.19611e+07|ns       |172.2          |60        |323.2           |1898.4   |
|BM_Robot/weighted/1/2/0/real_time_median                     |         5|1.34039e+08|3.18905e+07|ns       |170            |60        |324             |1914     |
|BM_Robot/weighted/1/2/0/real_time_stddev                     |         5|1.66666e+06|636968     |ns       |4.91935        |0         |13.8816         |45.225   |
|BM_Robot/weighted/2/2/0/real_time_mean                       |         5|1.32765e+08|3.20766e+07|ns       |170.6          |60        |312             |1939.6   |
|BM_Robot/weighted/2/2/0/real_time_median                     |         5|1.35512e+08|3.21777e+07|ns       |171            |60        |306             |1947     |
|BM_Robot/weighted/2/2/0/real_time_stddev                     |         5|5.15677e+06|506630     |ns       |1.51658        |0         |11.1355         |77.6647  |
|BM_Robot/weighted/4/2/0/real_time_mean                       |         5|1.36025e+08|3.25298e+07|ns       |170.4          |60        |318             |2043     |
|BM_Robot/weighted/4/2/0/real_time_median                     |         5|1.37029e+08|3.25727e+07|ns       |171            |60        |321             |2064     |
|BM_Robot/weighted/4/2/0/real_time_stddev                     |         5|4.39974e+06|318675     |ns       |1.94936        |0         |9.79796         |50.2593  |
|BM_Robot/weighted/8/2/0/real_time_mean                       |         5|1.34205e+08|3.24339e+07|ns       |207.2          |72        |375.8           |2341.4   |
|BM_Robot/weighted/8/2/0/real_time_median                     |         5|1.34814e+08|3.22412e+07|ns       |207            |72        |381             |2362     |
|BM_Robot/weighted/8/2/0/real_time_stddev                     |         5|3.41585e+06|584371     |ns       |2.38747        |0         |10.5214         |91.7268  |
|BM_Robot/weighted/16/2/0/real_time_mean                      |         5|1.35288e+08|3.2294e+07 |ns       |171.8          |60        |325.8           |1973.2   |
|BM_Robot/weighted/16/2/0/real_time_median                    |         5|1.34634e+08|3.24388e+07|ns       |171            |60        |327             |1982     |
|BM_Robot/weighted/16/2/0/real_time_stddev                    |         5|2.82064e+06|412826     |ns       |1.30384        |0         |17.8241         |49.3325  |
|BM_Robot/weighted/1/4/0/real_time_mean                       |         5|1.37198e+08|3.23035e+07|ns       |171.8          |60        |326.6           |1978.2   |
|BM_Robot/weighted/1/4/0/real_time_median                     |         5|1.36695e+08|3.23036e+07|ns       |171            |60        |331             |1997     |
|BM_Robot/weighted/1/4/0/real_time_stddev                     |         5|4.28954e+06|548583     |ns       |1.92354        |0         |17.6437         |84.236   |
|BM_Robot/weighted/2/4/0/real_time_mean                       |         5|1.34639e+08|3.21609e+07|ns       |171.2          |60        |316.2           |1926.4   |
|BM_Robot/weighted/2/4/0/real_time_median                     |         5|1.35644e+08|3.21873e+07|ns       |172            |60        |323             |1901     |
|BM_Robot/weighted/2/4/0/real_time_stddev                     |         5|2.67352e+06|251627     |ns       |1.64317        |0         |13.2174         |49.6568  |
|BM_Robot/weighted/4/4/0/real_time_mean                       |         5|1.35276e+08|3.22341e+07|ns       |171            |60        |309.6           |1975.2   |
|BM_Robot/weighted/4/4/0/real_time_median                     |         5|1.36821e+08|3.21572e+07|ns       |171            |60        |306             |1957     |
|BM_Robot/weighted/4/4/0/real_time_stddev                     |         5|4.33324e+06|307300     |ns       |1.58114        |0         |8.87694         |71.0472  |
|BM_Robot/weighted/8/4/0/real_time_mean                       |         5| 1.3854e+08|3.27329e+07|ns       |171.6          |60        |318             |2026.4   |
|BM_Robot/weighted/8/4/0/real_time_median                     |         5|1.38655e+08|3.26069e+07|ns       |172            |60        |320             |2005     |
|BM_Robot/weighted/8/4/0/real_time_stddev                     |         5|4.17757e+06|316380     |ns       |2.50998        |0         |11.4237         |67.4225  |
|BM_Robot/weighted/16/4/0/real_time_mean                      |         5|1.35941e+08|3.28895e+07|ns       |171.2          |60        |316.2           |2020.2   |
|BM_Robot/weighted/16/4/0/real_time_median                    |         5|1.35456e+08|3.28247e+07|ns       |171            |60        |317             |2053     |
|BM_Robot/weighted/16/4/0/real_time_stddev                    |         5|6.11489e+06|1.01548e+06|ns       |2.28035        |0         |13.1795         |94.2056  |
|BM_Robot/weighted/1/8/0/real_time_mean                       |         5|1.37695e+08|3.23488e+07|ns       |171.8          |60        |315             |1953.8   |
|BM_Robot/weighted/1/8/0/real_time_median                     |         5|1.36534e+08|3.24624e+07|ns       |171            |60        |314             |1956     |
|BM_Robot/weighted/1/8/0/real_time_stddev                     |         5|4.40716e+06|604751     |ns       |2.58844        |0         |8.06226         |49.6961  |
|BM_Robot/weighted/2/8/0/real_time_mean                       |         5|1.35437e+08|3.20151e+07|ns       |205.8          |72        |380.6           |2272.8   |
|BM_Robot/weighted/2/8/0/real_time_median                     |         5|1.34607e+08|3.1994e+07 |ns       |206            |72        |372             |2295     |
|BM_Robot/weighted/2/8/0/real_time_stddev                     |         5|2.24069e+06|143787     |ns       |1.09545        |0         |21.9727         |38.7711  |
|BM_Robot/weighted/4/8/0/real_time_mean                       |         5|1.34161e+08|3.18155e+07|ns       |170.4          |60        |317.4           |1898.8   |
|BM_Robot/weighted/4/8/0/real_time_median                     |         5|1.33265e+08|3.16291e+07|ns       |170            |60        |316             |1911     |
|BM_Robot/weighted/4/8/0/real_time_stddev                     |         5|3.52077e+06|367339     |ns       |2.07364        |0         |12.7004         |87.6909  |
|BM_Robot/weighted/8/8/0/real_time_mean                       |         5|1.35962e+08|3.20828e+07|ns       |170.2          |60        |319.4           |1933.6   |
|BM_Robot/weighted/8/8/0/real_time_median                     |         5|1.36187e+08|3.21335e+07|ns       |171            |60        |319             |1915     |
|BM_Robot/weighted/8/8/0/real_time_stddev                     |         5| 3.3201e+06|354772     |ns       |1.30384        |0         |9.2358          |71.5248  |
|BM_Robot/weighted/16/8/0/real_time_mean                      |         5| 1.3342e+08|3.2509e+07 |ns       |171            |60        |318.6           |2012.8   |
|BM_Robot/weighted/16/8/0/real_time_median                    |         5|1.33317e+08|3.25374e+07|ns       |171            |60        |321             |2022     |
|BM_Robot/weighted/16/8/0/real_time_stddev                    |         5|4.59775e+06|334420     |ns       |1              |0         |11.9708         |80.3536  |
|BM_Robot/weighted/1/16/0/real_time_mean                      |         5| 1.3713e+08|3.2003e+07 |ns       |171.4          |60        |326.6           |1887.8   |
|BM_Robot/weighted/1/16/0/real_time_median                    |         5|1.36973e+08|3.19969e+07|ns       |171            |60        |324             |1898     |
|BM_Robot/weighted/1/16/0/real_time_stddev                    |         5|  2.277e+06|279959     |ns       |1.14018        |0         |7.89303         |35.1169  |
|BM_Robot/weighted/2/16/0/real_time_mean                      |         5|1.35625e+08|3.20435e+07|ns       |171.6          |60        |320.4           |1877.2   |
|BM_Robot/weighted/2/16/0/real_time_median                    |         5|1.35634e+08|3.22141e+07|ns       |171            |60        |325             |1910     |
|BM_Robot/weighted/2/16/0/real_time_stddev                    |         5|     910311|312548     |ns       |1.81659        |0         |17.9248         |79.3958  |
|BM_Robot/weighted/4/16/0/real_time_mean                      |         5|1.33762e+08|3.18413e+07|ns       |171.2          |60        |310.4           |1884     |
|BM_Robot/weighted/4/16/0/real_time_median                    |         5|1.33495e+08|3.20822e+07|ns       |171            |60        |310             |1917     |
|BM_Robot/weighted/4/16/0/real_time_stddev                    |         5|2.48677e+06|418632     |ns       |2.28035        |0         |9.86408         |58.0646  |
|BM_Robot/weighted/8/16/0/real_time_mean                      |         5|1.32773e+08|3.18931e+07|ns       |170.4          |60        |306.8           |1891.8   |
|BM_Robot/weighted/8/16/0/real_time_median                    |         5|1.31857e+08|3.19283e+07|ns       |170            |60        |304             |1942     |
|BM_Robot/weighted/8/16/0/real_time_stddev                    |         5| 3.9641e+06|351633     |ns       |1.81659        |0         |18.4038         |99.2582  |
|BM_Robot/weighted/16/16/0/real_time_mean                     |         5| 1.3532e+08|3.21541e+07|ns       |170.8          |60        |316             |1948     |
|BM_Robot/weighted/16/16/0/real_time_median                   |         5|1.36365e+08|3.21919e+07|ns       |170            |60        |317             |1947     |
|BM_Robot/weighted/16/16/0/real_time_stddev                   |         5| 5.8552e+06|344652     |ns       |2.94958        |0         |10.1242         |73.4643  |
|BM_Robot/weighted/1/1/1/real_time_mean                       |         5|3.13251e+09|1.55746e+08|ns       |56.4           |12        |1368            |3703.4   |
|BM_Robot/weighted/1/1/1/real_time_median                     |         5| 3.1257e+09|1.60496e+08|ns       |56             |12        |1302            |3737     |
|BM_Robot/weighted/1/1/1/real_time_stddev                     |         5|1.54085e+08|9.54599e+06|ns       |1.51658        |0         |228.479         |61.2315  |
|BM_Robot/weighted/2/1/1/real_time_mean                       |         5|2.22868e+09|1.14762e+08|ns       |43.6           |12        |685.2           |3021.4   |
|BM_Robot/weighted/2/1/1/real_time_median                     |         5|2.23941e+09|1.14188e+08|ns       |38             |12        |688             |3029     |
|BM_Robot/weighted/2/1/1/real_time_stddev                     |         5|2.55689e+07|7.1326e+06 |ns       |7.66812        |0         |18.1439         |24.7144  |
|BM_Robot/weighted/4/1/1/real_time_mean                       |         5|4.96812e+08|5.0915e+07 |ns       |37.4           |12        |150.8           |1014     |
|BM_Robot/weighted/4/1/1/real_time_median                     |         5|5.01445e+08|4.98192e+07|ns       |37             |12        |145             |1007     |
|BM_Robot/weighted/4/1/1/real_time_stddev                     |         5|2.03709e+07|3.21546e+06|ns       |0.547723       |0         |10.7098         |42.1426  |
|BM_Robot/weighted/8/1/1/real_time_mean                       |         5|1.79713e+08|3.37337e+07|ns       |172.6          |60        |416.4           |2268.4   |
|BM_Robot/weighted/8/1/1/real_time_median                     |         5|1.42576e+08|3.25172e+07|ns       |172            |60        |314             |1992     |
|BM_Robot/weighted/8/1/1/real_time_stddev                     |         5|8.15097e+07|2.92502e+06|ns       |1.34164        |0         |218.704         |635.043  |
|BM_Robot/weighted/16/1/1/real_time_mean                      |         5|1.59807e+08|3.32224e+07|ns       |171.6          |60        |378.8           |2209.4   |
|BM_Robot/weighted/16/1/1/real_time_median                    |         5|1.41835e+08|3.25979e+07|ns       |172            |60        |326             |1992     |
|BM_Robot/weighted/16/1/1/real_time_stddev                    |         5|4.64335e+07|1.8891e+06 |ns       |1.67332        |0         |133.674         |479.27   |
|BM_Robot/weighted/1/2/1/real_time_mean                       |         5|3.14019e+09|1.55691e+08|ns       |57.8           |12        |1555.4          |3724.6   |
|BM_Robot/weighted/1/2/1/real_time_median                     |         5|3.11474e+09|1.52489e+08|ns       |58             |12        |1538            |3701     |
|BM_Robot/weighted/1/2/1/real_time_stddev                     |         5|1.04349e+08|8.85077e+06|ns       |1.30384        |0         |102.451         |65.569   |
|BM_Robot/weighted/2/2/1/real_time_mean                       |         5|1.80044e+09|1.04165e+08|ns       |40             |12        |589.8           |2674.4   |
|BM_Robot/weighted/2/2/1/real_time_median                     |         5|1.80777e+09|1.02856e+08|ns       |38             |12        |585             |2692     |
|BM_Robot/weighted/2/2/1/real_time_stddev                     |         5|4.02339e+07|8.636e+06  |ns       |4.47214        |0         |15.1063         |45.4896  |
|BM_Robot/weighted/4/2/1/real_time_mean                       |         5|4.18426e+08|4.56765e+07|ns       |73.8           |24        |262             |1756.4   |
|BM_Robot/weighted/4/2/1/real_time_median                     |         5|4.23295e+08|4.5541e+07 |ns       |74             |24        |267             |1801     |
|BM_Robot/weighted/4/2/1/real_time_stddev                     |         5| 1.5541e+07|1.29454e+06|ns       |0.83666        |0         |19.2873         |69.723   |
|BM_Robot/weighted/8/2/1/real_time_mean                       |         5|1.39678e+08|3.19952e+07|ns       |171.8          |60        |319.8           |1940.4   |
|BM_Robot/weighted/8/2/1/real_time_median                     |         5|1.40893e+08|3.20332e+07|ns       |173            |60        |319             |1937     |
|BM_Robot/weighted/8/2/1/real_time_stddev                     |         5|3.25904e+06|344423     |ns       |2.77489        |0         |6.97854         |89.7959  |
|BM_Robot/weighted/16/2/1/real_time_mean                      |         5| 1.3741e+08|3.25099e+07|ns       |172.2          |60        |325.4           |1989.8   |
|BM_Robot/weighted/16/2/1/real_time_median                    |         5|1.38332e+08|3.26623e+07|ns       |172            |60        |332             |2020     |
|BM_Robot/weighted/16/2/1/real_time_stddev                    |         5|4.43434e+06|483969     |ns       |1.30384        |0         |17.5014         |64.5577  |
|BM_Robot/weighted/1/4/1/real_time_mean                       |         5|2.82832e+09|1.34696e+08|ns       |43.2           |12        |1322.6          |3546.6   |
|BM_Robot/weighted/1/4/1/real_time_median                     |         5| 2.8328e+09|1.31722e+08|ns       |38             |12        |1281            |3547     |
|BM_Robot/weighted/1/4/1/real_time_stddev                     |         5|7.26228e+07|1.56562e+07|ns       |7.42967        |0         |73.7177         |78.8086  |
|BM_Robot/weighted/2/4/1/real_time_mean                       |         5|1.27166e+09|8.11416e+07|ns       |40             |12        |453.4           |2050.6   |
|BM_Robot/weighted/2/4/1/real_time_median                     |         5| 1.2664e+09|7.87441e+07|ns       |38             |12        |455             |2053     |
|BM_Robot/weighted/2/4/1/real_time_stddev                     |         5|3.63053e+07|7.60411e+06|ns       |4.47214        |0         |12.1778         |31.7065  |
|BM_Robot/weighted/4/4/1/real_time_mean                       |         5|3.19215e+08|4.00951e+07|ns       |73.8           |24        |216.6           |1319.2   |
|BM_Robot/weighted/4/4/1/real_time_median                     |         5|3.19379e+08|4.01476e+07|ns       |74             |24        |215             |1329     |
|BM_Robot/weighted/4/4/1/real_time_stddev                     |         5|2.06845e+06|589098     |ns       |0.447214       |0         |13.5388         |28.7437  |
|BM_Robot/weighted/8/4/1/real_time_mean                       |         5|1.38147e+08|3.19837e+07|ns       |172.6          |60        |307.6           |1904.4   |
|BM_Robot/weighted/8/4/1/real_time_median                     |         5|1.35682e+08|3.18922e+07|ns       |173            |60        |302             |1902     |
|BM_Robot/weighted/8/4/1/real_time_stddev                     |         5|4.96595e+06|385998     |ns       |2.07364        |0         |14.6048         |66.935   |
|BM_Robot/weighted/16/4/1/real_time_mean                      |         5| 1.4107e+08|3.20377e+07|ns       |170.4          |60        |332.8           |1938.2   |
|BM_Robot/weighted/16/4/1/real_time_median                    |         5| 1.4235e+08|3.22427e+07|ns       |170            |60        |336             |1951     |
|BM_Robot/weighted/16/4/1/real_time_stddev                    |         5|2.50728e+06|530655     |ns       |1.67332        |0         |9.57601         |106.79   |
|BM_Robot/weighted/1/8/1/real_time_mean                       |         5|1.55675e+09|8.97759e+07|ns       |42             |12        |570.2           |2323.8   |
|BM_Robot/weighted/1/8/1/real_time_median                     |         5|1.56911e+09|8.44215e+07|ns       |38             |12        |568             |2331     |
|BM_Robot/weighted/1/8/1/real_time_stddev                     |         5|1.02671e+08|1.17323e+07|ns       |5.47723        |0         |38.2126         |59.6884  |
|BM_Robot/weighted/2/8/1/real_time_mean                       |         5|5.67028e+08|5.12432e+07|ns       |37             |12        |200.6           |1065     |
|BM_Robot/weighted/2/8/1/real_time_median                     |         5|5.80393e+08|5.06104e+07|ns       |37             |12        |205             |1062     |
|BM_Robot/weighted/2/8/1/real_time_stddev                     |         5|3.03904e+07|2.59411e+06|ns       |0.707107       |0         |9.07193         |38.3927  |
|BM_Robot/weighted/4/8/1/real_time_mean                       |         5|1.55963e+08|3.20519e+07|ns       |138.6          |48        |273.4           |1518     |
|BM_Robot/weighted/4/8/1/real_time_median                     |         5|1.54559e+08|3.21819e+07|ns       |138            |48        |272             |1515     |
|BM_Robot/weighted/4/8/1/real_time_stddev                     |         5|5.56668e+06|521041     |ns       |0.894427       |0         |13.0499         |57.7451  |
|BM_Robot/weighted/8/8/1/real_time_mean                       |         5| 1.5187e+08|3.19673e+07|ns       |170.4          |60        |352.8           |1934.6   |
|BM_Robot/weighted/8/8/1/real_time_median                     |         5|1.42018e+08|3.1203e+07 |ns       |170            |60        |311             |1806     |
|BM_Robot/weighted/8/8/1/real_time_stddev                     |         5|2.61653e+07|1.68814e+06|ns       |1.51658        |0         |92.4078         |313.664  |
|BM_Robot/weighted/16/8/1/real_time_mean                      |         5|1.37666e+08|3.21497e+07|ns       |171.2          |60        |325.6           |1952     |
|BM_Robot/weighted/16/8/1/real_time_median                    |         5|1.37937e+08|3.21697e+07|ns       |172            |60        |321             |1957     |
|BM_Robot/weighted/16/8/1/real_time_stddev                    |         5|3.54067e+06|264666     |ns       |1.09545        |0         |11.5672         |57.5022  |
|BM_Robot/weighted/1/16/1/real_time_mean                      |         5|2.61693e+08|3.69629e+07|ns       |70.2           |24        |197.4           |1183.2   |
|BM_Robot/weighted/1/16/1/real_time_median                    |         5|2.40685e+08|3.70258e+07|ns       |70             |24        |203             |1143     |
|BM_Robot/weighted/1/16/1/real_time_stddev                    |         5|3.51705e+07|1.41629e+06|ns       |1.09545        |0         |26.2355         |112.538  |
|BM_Robot/weighted/2/16/1/real_time_mean                      |         5|1.81104e+08|3.3264e+07 |ns       |136.8          |48        |291.4           |1741.2   |
|BM_Robot/weighted/2/16/1/real_time_median                    |         5| 1.7599e+08|3.32033e+07|ns       |137            |48        |294             |1720     |
|BM_Robot/weighted/2/16/1/real_time_stddev                    |         5| 1.2965e+07|582676     |ns       |1.30384        |0         |23.2766         |78.4678  |
|BM_Robot/weighted/4/16/1/real_time_mean                      |         5|1.57218e+08|3.16873e+07|ns       |137.4          |48        |274.2           |1504.2   |
|BM_Robot/weighted/4/16/1/real_time_median                    |         5|1.57505e+08|3.17274e+07|ns       |138            |48        |275             |1502     |
|BM_Robot/weighted/4/16/1/real_time_stddev                    |         5|2.95659e+06|478463     |ns       |1.51658        |0         |3.11448         |38.887   |
|BM_Robot/weighted/8/16/1/real_time_mean                      |         5|1.37564e+08|3.15994e+07|ns       |171.2          |60        |324.2           |1863.6   |
|BM_Robot/weighted/8/16/1/real_time_median                    |         5|1.36787e+08|3.16276e+07|ns       |172            |60        |322             |1865     |
|BM_Robot/weighted/8/16/1/real_time_stddev                    |         5|2.71962e+06|243650     |ns       |1.64317        |0         |8.07465         |14.1527  |
|BM_Robot/weighted/16/16/1/real_time_mean                     |         5| 1.4236e+08|3.15701e+07|ns       |169            |60        |303.4           |1890.2   |
|BM_Robot/weighted/16/16/1/real_time_median                   |         5|1.42709e+08|3.15174e+07|ns       |168            |60        |305             |1886     |
|BM_Robot/weighted/16/16/1/real_time_stddev                   |         5|2.57393e+06|288148     |ns       |1.87083        |0         |17.9527         |95.7951  |
|BM_Robot/weighted/1/1/2/real_time_mean                       |         5|3.34946e+09|1.75336e+08|ns       |64.4           |12        |1533            |3831.6   |
|BM_Robot/weighted/1/1/2/real_time_median                     |         5|3.36829e+09|1.79218e+08|ns       |64             |12        |1582            |3824     |
|BM_Robot/weighted/1/1/2/real_time_stddev                     |         5|6.94487e+07|8.89722e+06|ns       |1.14018        |0         |129.752         |38.3575  |
|BM_Robot/weighted/2/1/2/real_time_mean                       |         5|3.11234e+09|1.55412e+08|ns       |57             |12        |1210.6          |3684.4   |
|BM_Robot/weighted/2/1/2/real_time_median                     |         5|3.13151e+09|1.55771e+08|ns       |57             |12        |1216            |3694     |
|BM_Robot/weighted/2/1/2/real_time_stddev                     |         5|5.13313e+07|6.6384e+06 |ns       |2.91548        |0         |46.2039         |21.5824  |
|BM_Robot/weighted/4/1/2/real_time_mean                       |         5|2.22964e+09|1.17312e+08|ns       |40             |12        |681.4           |3052.6   |
|BM_Robot/weighted/4/1/2/real_time_median                     |         5|2.23813e+09|1.08846e+08|ns       |38             |12        |686             |3046     |
|BM_Robot/weighted/4/1/2/real_time_stddev                     |         5| 5.5928e+07|1.33487e+07|ns       |4.47214        |0         |13.2966         |17.7285  |
|BM_Robot/weighted/8/1/2/real_time_mean                       |         5|5.35255e+08|5.28419e+07|ns       |37             |12        |154.4           |1091.2   |
|BM_Robot/weighted/8/1/2/real_time_median                     |         5| 5.3758e+08|5.47777e+07|ns       |37             |12        |153             |1092     |
|BM_Robot/weighted/8/1/2/real_time_stddev                     |         5|1.71504e+07|3.11359e+06|ns       |1              |0         |5.17687         |3.03315  |
|BM_Robot/weighted/16/1/2/real_time_mean                      |         5|1.43122e+08|3.22572e+07|ns       |173            |60        |309.4           |1939     |
|BM_Robot/weighted/16/1/2/real_time_median                    |         5| 1.4346e+08|3.21646e+07|ns       |173            |60        |309             |1957     |
|BM_Robot/weighted/16/1/2/real_time_stddev                    |         5|2.69188e+06|538707     |ns       |1              |0         |20.4034         |81.9176  |
|BM_Robot/weighted/1/2/2/real_time_mean                       |         5|3.42105e+09|1.7632e+08 |ns       |66.6           |12        |1706.2          |3876.6   |
|BM_Robot/weighted/1/2/2/real_time_median                     |         5|3.46999e+09|1.81179e+08|ns       |65             |12        |1710            |3880     |
|BM_Robot/weighted/1/2/2/real_time_stddev                     |         5|1.15445e+08|1.06236e+07|ns       |3.20936        |0         |53.2513         |15.9154  |
|BM_Robot/weighted/2/2/2/real_time_mean                       |         5|3.08338e+09|1.56221e+08|ns       |54.6           |12        |1320.8          |3676.6   |
|BM_Robot/weighted/2/2/2/real_time_median                     |         5|3.07115e+09|1.54879e+08|ns       |54             |12        |1262            |3646     |
|BM_Robot/weighted/2/2/2/real_time_stddev                     |         5|7.09977e+07|2.86959e+06|ns       |1.34164        |0         |179.842         |49.3184  |
|BM_Robot/weighted/4/2/2/real_time_mean                       |         5|2.03496e+09|1.11342e+08|ns       |42             |12        |621             |2897.6   |
|BM_Robot/weighted/4/2/2/real_time_median                     |         5|1.96179e+09|1.12193e+08|ns       |38             |12        |600             |2836     |
|BM_Robot/weighted/4/2/2/real_time_stddev                     |         5|1.49688e+08|4.21247e+06|ns       |5.47723        |0         |44.1588         |105.424  |
|BM_Robot/weighted/8/2/2/real_time_mean                       |         5|4.83303e+08|5.12323e+07|ns       |37.2           |12        |151.2           |999.6    |
|BM_Robot/weighted/8/2/2/real_time_median                     |         5|4.92283e+08|5.03988e+07|ns       |37             |12        |156             |1024     |
|BM_Robot/weighted/8/2/2/real_time_stddev                     |         5| 3.3994e+07|3.51326e+06|ns       |0.447214       |0         |15.8177         |60.119   |
|BM_Robot/weighted/16/2/2/real_time_mean                      |         5|1.65191e+08|3.35723e+07|ns       |137.8          |48        |306.4           |1780.6   |
|BM_Robot/weighted/16/2/2/real_time_median                    |         5| 1.4015e+08|3.27031e+07|ns       |138            |48        |254             |1619     |
|BM_Robot/weighted/16/2/2/real_time_stddev                    |         5|5.59742e+07|2.26275e+06|ns       |0.447214       |0         |111.959         |402.974  |
|BM_Robot/weighted/1/4/2/real_time_mean                       |         5|3.51098e+09|1.7564e+08 |ns       |65             |12        |1821.2          |3896.6   |
|BM_Robot/weighted/1/4/2/real_time_median                     |         5|3.51404e+09|1.78138e+08|ns       |64             |12        |1821            |3896     |
|BM_Robot/weighted/1/4/2/real_time_stddev                     |         5|6.19234e+07|1.06406e+07|ns       |3.53553        |0         |29.8781         |4.39318  |
|BM_Robot/weighted/2/4/2/real_time_mean                       |         5|3.18858e+09|1.62617e+08|ns       |58.6           |12        |1558.2          |3755.6   |
|BM_Robot/weighted/2/4/2/real_time_median                     |         5|3.12547e+09|1.60823e+08|ns       |59             |12        |1522            |3739     |
|BM_Robot/weighted/2/4/2/real_time_stddev                     |         5|1.21656e+08|8.72678e+06|ns       |3.04959        |0         |63.8921         |44.9144  |
|BM_Robot/weighted/4/4/2/real_time_mean                       |         5|1.83723e+09|1.05274e+08|ns       |42             |12        |593.6           |2694.2   |
|BM_Robot/weighted/4/4/2/real_time_median                     |         5|1.82338e+09|1.005e+08  |ns       |38             |12        |602             |2699     |
|BM_Robot/weighted/4/4/2/real_time_stddev                     |         5|5.28388e+07|1.05827e+07|ns       |5.47723        |0         |15.7099         |32.6757  |
|BM_Robot/weighted/8/4/2/real_time_mean                       |         5|4.22699e+08|4.67922e+07|ns       |74.6           |24        |271.4           |1776.2   |
|BM_Robot/weighted/8/4/2/real_time_median                     |         5|4.26906e+08|4.70543e+07|ns       |75             |24        |278             |1786     |
|BM_Robot/weighted/8/4/2/real_time_stddev                     |         5|1.29141e+07|1.47233e+06|ns       |0.547723       |0         |15.6621         |50.5341  |
|BM_Robot/weighted/16/4/2/real_time_mean                      |         5| 1.4154e+08|3.22077e+07|ns       |173.2          |60        |318.2           |1907.8   |
|BM_Robot/weighted/16/4/2/real_time_median                    |         5|1.41016e+08|3.22274e+07|ns       |173            |60        |315             |1935     |
|BM_Robot/weighted/16/4/2/real_time_stddev                    |         5|4.18565e+06|531499     |ns       |0.83666        |0         |8.8713          |77.6833  |
|BM_Robot/weighted/1/8/2/real_time_mean                       |         5| 3.4595e+09|1.81604e+08|ns       |73.4           |12        |1692.2          |3864.4   |
|BM_Robot/weighted/1/8/2/real_time_median                     |         5|3.46958e+09|1.82194e+08|ns       |73             |12        |1696            |3856     |
|BM_Robot/weighted/1/8/2/real_time_stddev                     |         5|1.01146e+08|1.68704e+07|ns       |7.76531        |0         |54.3618         |15.2414  |
|BM_Robot/weighted/2/8/2/real_time_mean                       |         5|2.87054e+09|1.37263e+08|ns       |44.4           |12        |1318.6          |3562.6   |
|BM_Robot/weighted/2/8/2/real_time_median                     |         5|2.86637e+09|1.30793e+08|ns       |38             |12        |1328            |3572     |
|BM_Robot/weighted/2/8/2/real_time_stddev                     |         5|5.20806e+07|1.16306e+07|ns       |8.76356        |0         |30.9241         |37.5473  |
|BM_Robot/weighted/4/8/2/real_time_mean                       |         5|1.34482e+09|8.00441e+07|ns       |38             |12        |486.4           |2120     |
|BM_Robot/weighted/4/8/2/real_time_median                     |         5|1.36443e+09|7.97054e+07|ns       |38             |12        |491             |2142     |
|BM_Robot/weighted/4/8/2/real_time_stddev                     |         5|6.61693e+07|3.49074e+06|ns       |0              |0         |35.1966         |73.8884  |
|BM_Robot/weighted/8/8/2/real_time_mean                       |         5|3.43075e+08|4.00955e+07|ns       |73.4           |24        |250.6           |1394.6   |
|BM_Robot/weighted/8/8/2/real_time_median                     |         5| 3.1344e+08|3.92042e+07|ns       |73             |24        |212             |1287     |
|BM_Robot/weighted/8/8/2/real_time_stddev                     |         5|6.90565e+07|1.97301e+06|ns       |0.547723       |0         |92.5705         |249.173  |
|BM_Robot/weighted/16/8/2/real_time_mean                      |         5|1.39328e+08|3.18895e+07|ns       |172.6          |60        |313.4           |1872     |
|BM_Robot/weighted/16/8/2/real_time_median                    |         5|1.36047e+08|3.20274e+07|ns       |172            |60        |305             |1924     |
|BM_Robot/weighted/16/8/2/real_time_stddev                    |         5|6.94247e+06|514403     |ns       |1.34164        |0         |22.7222         |80.486   |
|BM_Robot/weighted/1/16/2/real_time_mean                      |         5|2.50203e+09|1.11275e+08|ns       |39.6           |12        |926             |3197.8   |
|BM_Robot/weighted/1/16/2/real_time_median                    |         5|2.53333e+09|1.10568e+08|ns       |40             |12        |924             |3219     |
|BM_Robot/weighted/1/16/2/real_time_stddev                    |         5|7.21059e+07|5.39833e+06|ns       |0.547723       |0         |39.1088         |54.1406  |
|BM_Robot/weighted/2/16/2/real_time_mean                      |         5| 1.4514e+09|8.73883e+07|ns       |40             |12        |526.4           |2245.8   |
|BM_Robot/weighted/2/16/2/real_time_median                    |         5|1.46478e+09|8.54768e+07|ns       |38             |12        |524             |2250     |
|BM_Robot/weighted/2/16/2/real_time_stddev                    |         5|5.75755e+07|7.01169e+06|ns       |4.47214        |0         |22.8867         |75.3671  |
|BM_Robot/weighted/4/16/2/real_time_mean                      |         5|6.12108e+08|5.66391e+07|ns       |40.6           |12        |208             |1120.4   |
|BM_Robot/weighted/4/16/2/real_time_median                    |         5|6.29122e+08|5.4559e+07 |ns       |37             |12        |212             |1138     |
|BM_Robot/weighted/4/16/2/real_time_stddev                    |         5|5.34935e+07|6.96824e+06|ns       |4.9295         |0         |13.5093         |50.5351  |
|BM_Robot/weighted/8/16/2/real_time_mean                      |         5|1.64344e+08|3.23207e+07|ns       |138.4          |48        |276.2           |1573.8   |
|BM_Robot/weighted/8/16/2/real_time_median                    |         5|1.64643e+08|3.23301e+07|ns       |138            |48        |280             |1599     |
|BM_Robot/weighted/8/16/2/real_time_stddev                    |         5|1.10648e+07|541543     |ns       |0.547723       |0         |15.4661         |84.8864  |
|BM_Robot/weighted/16/16/2/real_time_mean                     |         5|1.39908e+08|3.16773e+07|ns       |170            |60        |327.2           |1880     |
|BM_Robot/weighted/16/16/2/real_time_median                   |         5|1.38146e+08|3.16423e+07|ns       |171            |60        |331             |1889     |
|BM_Robot/weighted/16/16/2/real_time_stddev                   |         5|3.07919e+06|391336     |ns       |2.64575        |0         |9.20326         |54.461   |
|BM_Railroad/single_heuristic/0/real_time_mean                |         5|5.77793e+09|1.55107e+08|ns       |55.4           |144       |7388.8          |18467.8  |
|BM_Railroad/single_heuristic/0/real_time_median              |         5|5.72673e+09|1.57048e+08|ns       |54             |144       |7552            |18447    |
|BM_Railroad/single_heuristic/0/real_time_stddev              |         5|1.36089e+08|8.4365e+06 |ns       |3.78153        |0         |585.007         |75.546   |
|BM_Railroad/single_heuristic/1/real_time_mean                |         5|1.49909e+09|8.09232e+07|ns       |72.8           |144       |5292            |10851.2  |
|BM_Railroad/single_heuristic/1/real_time_median              |         5| 1.3053e+09|7.36438e+07|ns       |63             |144       |4980            |10128    |
|BM_Railroad/single_heuristic/1/real_time_stddev              |         5|5.53365e+08|1.75508e+07|ns       |35.8776        |0         |1035.37         |2160.13  |
|BM_Railroad/single_heuristic/2/real_time_mean                |         5|1.07623e+09|6.27292e+07|ns       |62             |144       |6174            |9085.2   |
|BM_Railroad/single_heuristic/2/real_time_median              |         5|1.13282e+09|6.60087e+07|ns       |64             |144       |6677            |9539     |
|BM_Railroad/single_heuristic/2/real_time_stddev              |         5|1.72542e+08|6.10498e+06|ns       |6.78233        |0         |969.837         |1052.02  |
|BM_Railroad/single_heuristic/3/real_time_mean                |         5|1.21532e+09|8.13354e+07|ns       |33.2           |144       |2180.4          |9799.6   |
|BM_Railroad/single_heuristic/3/real_time_median              |         5|1.02312e+09|7.58864e+07|ns       |37             |144       |1949            |8917     |
|BM_Railroad/single_heuristic/3/real_time_stddev              |         5|4.40235e+08|1.50691e+07|ns       |10.4976        |0         |494.238         |2265.35  |
|BM_Railroad/single_heuristic/4/real_time_mean                |         5|6.46951e+09|1.58706e+08|ns       |59.2           |144       |3095.6          |18005.2  |
|BM_Railroad/single_heuristic/4/real_time_median              |         5|6.49606e+09|1.58982e+08|ns       |56             |144       |3064            |17989    |
|BM_Railroad/single_heuristic/4/real_time_stddev              |         5|8.93966e+07|5.75811e+06|ns       |7.56307        |0         |78.6912         |76.5323  |
|BM_Railroad/single_heuristic/5/real_time_mean                |         5|2.04094e+09|1.19935e+08|ns       |54.8           |144       |3272            |13813.6  |
|BM_Railroad/single_heuristic/5/real_time_median              |         5|1.78051e+09|1.21075e+08|ns       |50             |144       |2783            |13579    |
|BM_Railroad/single_heuristic/5/real_time_stddev              |         5|6.14352e+08|1.38076e+07|ns       |23.435         |0         |834.024         |1746.47  |
|BM_Railroad/single_heuristic_single_thread/0/real_time_mean  |         5|5.27865e+10|5.27227e+10|ns       |55.4           |144       |7839.6          |18329.8  |
|BM_Railroad/single_heuristic_single_thread/0/real_time_median|         5|5.28433e+10|5.27799e+10|ns       |55             |144       |7880            |18320    |
|BM_Railroad/single_heuristic_single_thread/0/real_time_stddev|         5|3.03728e+08|3.03085e+08|ns       |3.36155        |0         |184.454         |49.555   |
|BM_Railroad/single_heuristic_single_thread/1/real_time_mean  |         5| 1.0498e+10|1.04851e+10|ns       |58             |144       |8378.6          |11668.4  |
|BM_Railroad/single_heuristic_single_thread/1/real_time_median|         5|1.27838e+10|1.2768e+10 |ns       |57             |144       |9439            |13178    |
|BM_Railroad/single_heuristic_single_thread/1/real_time_stddev|         5|3.79416e+09|3.78973e+09|ns       |10.0747        |0         |1532.93         |2214.75  |
|BM_Railroad/single_heuristic_single_thread/2/real_time_mean  |         5|5.29494e+09|5.28799e+09|ns       |62.6           |144       |5380            |8082.2   |
|BM_Railroad/single_heuristic_single_thread/2/real_time_median|         5|5.38331e+09|5.37636e+09|ns       |55             |144       |5276            |8210     |
|BM_Railroad/single_heuristic_single_thread/2/real_time_stddev|         5|1.10976e+09|1.10845e+09|ns       |17.2714        |0         |704.576         |1126.55  |
|BM_Railroad/single_heuristic_single_thread/3/real_time_mean  |         5|1.32394e+10|1.3223e+10 |ns       |47             |144       |3628            |11965.8  |
|BM_Railroad/single_heuristic_single_thread/3/real_time_median|         5|1.26046e+10|1.25888e+10|ns       |50             |144       |3670            |11896    |
|BM_Railroad/single_heuristic_single_thread/3/real_time_stddev|         5|1.07726e+09|1.07598e+09|ns       |11.5109        |0         |289.62          |607.771  |
|BM_Railroad/single_heuristic_single_thread/4/real_time_mean  |         5|6.38255e+10|6.37476e+10|ns       |61.6           |144       |3100.2          |17987.6  |
|BM_Railroad/single_heuristic_single_thread/4/real_time_median|         5|6.36193e+10|6.35425e+10|ns       |61             |144       |3072            |17972    |
|BM_Railroad/single_heuristic_single_thread/4/real_time_stddev|         5|1.02716e+09|1.02636e+09|ns       |7.46994        |0         |53.5789         |84.6422  |
|BM_Railroad/single_heuristic_single_thread/5/real_time_mean  |         5|1.53589e+10|1.53398e+10|ns       |60.8           |144       |3365.8          |13587.6  |
|BM_Railroad/single_heuristic_single_thread/5/real_time_median|         5|1.34456e+10|1.34287e+10|ns       |64             |144       |2965            |13224    |
|BM_Railroad/single_heuristic_single_thread/5/real_time_stddev|         5|6.75237e+09|6.74406e+09|ns       |15.1723        |0         |1138.49         |2403.26  |
|BM_Railroad/weighted_single_thread/16/4/1/real_time_mean     |         5|3.02135e+09|3.0171e+09 |ns       |39.6           |144       |3532.8          |5439.8   |
|BM_Railroad/weighted_single_thread/16/4/1/real_time_median   |         5|2.92117e+09|2.91706e+09|ns       |28             |144       |3502            |5219     |
|BM_Railroad/weighted_single_thread/16/4/1/real_time_stddev   |         5|8.34328e+08|8.33248e+08|ns       |20.7557        |0         |933.989         |930.856  |
|BM_Railroad/weighted/1/1/0/real_time_mean                    |         5|1.63203e+09|8.71457e+07|ns       |54.6           |144       |6154.4          |10944.6  |
|BM_Railroad/weighted/1/1/0/real_time_median                  |         5|1.56073e+09|8.5215e+07 |ns       |49             |144       |6370            |11007    |
|BM_Railroad/weighted/1/1/0/real_time_stddev                  |         5|2.30159e+08|7.82925e+06|ns       |10.4547        |0         |427.561         |901.057  |
|BM_Railroad/weighted/2/1/0/real_time_mean                    |         5| 1.8711e+09|9.64733e+07|ns       |57.4           |144       |6602.4          |12215.2  |
|BM_Railroad/weighted/2/1/0/real_time_median                  |         5|1.90958e+09|9.89883e+07|ns       |54             |144       |6229            |12360    |
|BM_Railroad/weighted/2/1/0/real_time_stddev                  |         5|2.74323e+08|1.14648e+07|ns       |7.63544        |0         |793.567         |1247.46  |
|BM_Railroad/weighted/4/1/0/real_time_mean                    |         5|1.45665e+09|8.01005e+07|ns       |55.6           |144       |5536.8          |10145.8  |
|BM_Railroad/weighted/4/1/0/real_time_median                  |         5|1.57082e+09|8.20423e+07|ns       |57             |144       |6076            |10706    |
|BM_Railroad/weighted/4/1/0/real_time_stddev                  |         5|5.25023e+08|2.18977e+07|ns       |13.8492        |0         |1286.76         |2845.9   |
|BM_Railroad/weighted/8/1/0/real_time_mean                    |         5|1.42347e+09|7.90612e+07|ns       |47.4           |144       |5453            |10133.4  |
|BM_Railroad/weighted/8/1/0/real_time_median                  |         5|1.52446e+09|8.04718e+07|ns       |46             |144       |5543            |10162    |
|BM_Railroad/weighted/8/1/0/real_time_stddev                  |         5|2.92177e+08|1.02237e+07|ns       |4.72229        |0         |581.259         |1909.37  |
|BM_Railroad/weighted/16/1/0/real_time_mean                   |         5|1.54673e+09|8.36333e+07|ns       |45.4           |144       |5660.2          |10453    |
|BM_Railroad/weighted/16/1/0/real_time_median                 |         5|1.47555e+09|7.92819e+07|ns       |49             |144       |5719            |10107    |
|BM_Railroad/weighted/16/1/0/real_time_stddev                 |         5|4.78204e+08|1.66076e+07|ns       |15.2742        |0         |823.051         |2402.69  |
|BM_Railroad/weighted/1/2/0/real_time_mean                    |         5|1.70878e+09|9.24101e+07|ns       |52             |144       |6412            |11428.2  |
|BM_Railroad/weighted/1/2/0/real_time_median                  |         5|1.70257e+09|9.70111e+07|ns       |45             |144       |6570            |11929    |
|BM_Railroad/weighted/1/2/0/real_time_stddev                  |         5| 2.7151e+08|1.08086e+07|ns       |12.3491        |0         |504.441         |1308.14  |
|BM_Railroad/weighted/2/2/0/real_time_mean                    |         5|1.72981e+09|9.12084e+07|ns       |46.8           |144       |6542.8          |11569.4  |
|BM_Railroad/weighted/2/2/0/real_time_median                  |         5| 1.7263e+09|9.67447e+07|ns       |50             |144       |6303            |11787    |
|BM_Railroad/weighted/2/2/0/real_time_stddev                  |         5|2.84284e+08|1.09444e+07|ns       |7.29383        |0         |784.82          |1312.75  |
|BM_Railroad/weighted/4/2/0/real_time_mean                    |         5|1.44508e+09|8.13834e+07|ns       |57             |144       |5650.6          |10201    |
|BM_Railroad/weighted/4/2/0/real_time_median                  |         5|1.53395e+09|8.91047e+07|ns       |55             |144       |5972            |11045    |
|BM_Railroad/weighted/4/2/0/real_time_stddev                  |         5|4.20616e+08|1.61259e+07|ns       |14.1598        |0         |713.628         |1991.63  |
|BM_Railroad/weighted/8/2/0/real_time_mean                    |         5|1.31093e+09|7.42307e+07|ns       |44.4           |144       |5582            |9624.2   |
|BM_Railroad/weighted/8/2/0/real_time_median                  |         5|1.04873e+09|6.74713e+07|ns       |43             |144       |4737            |7934     |
|BM_Railroad/weighted/8/2/0/real_time_stddev                  |         5|5.14432e+08|1.81558e+07|ns       |16.2727        |0         |1335.73         |2657.42  |
|BM_Railroad/weighted/16/2/0/real_time_mean                   |         5|1.56666e+09|8.35698e+07|ns       |50.8           |144       |5738.4          |10800    |
|BM_Railroad/weighted/16/2/0/real_time_median                 |         5|1.53731e+09|8.53639e+07|ns       |47             |144       |5817            |10930    |
|BM_Railroad/weighted/16/2/0/real_time_stddev                 |         5|3.51222e+08|1.49364e+07|ns       |11.6276        |0         |844.029         |2092.34  |
|BM_Railroad/weighted/1/4/0/real_time_mean                    |         5|1.42489e+09|7.94054e+07|ns       |44.6           |144       |5514.2          |9977.6   |
|BM_Railroad/weighted/1/4/0/real_time_median                  |         5|1.49383e+09|8.07531e+07|ns       |46             |144       |5595            |10290    |
|BM_Railroad/weighted/1/4/0/real_time_stddev                  |         5|2.48974e+08|1.18675e+07|ns       |5.12835        |0         |561.815         |1277.73  |
|BM_Railroad/weighted/2/4/0/real_time_mean                    |         5|1.76694e+09|9.43589e+07|ns       |54.4           |144       |6438.8          |12014    |
|BM_Railroad/weighted/2/4/0/real_time_median                  |         5|1.72683e+09|9.42366e+07|ns       |54             |144       |6675            |11691    |
|BM_Railroad/weighted/2/4/0/real_time_stddev                  |         5|3.24431e+08|1.04037e+07|ns       |5.68331        |0         |496.824         |1266.58  |
|BM_Railroad/weighted/4/4/0/real_time_mean                    |         5|2.16703e+09|1.07719e+08|ns       |46.8           |144       |7180.2          |13526    |
|BM_Railroad/weighted/4/4/0/real_time_median                  |         5|2.22657e+09|1.11384e+08|ns       |53             |144       |7094            |13632    |
|BM_Railroad/weighted/4/4/0/real_time_stddev                  |         5|1.97972e+08|5.92207e+06|ns       |15.2872        |0         |579.274         |798.952  |
|BM_Railroad/weighted/8/4/0/real_time_mean                    |         5|1.37946e+09|8.01645e+07|ns       |49.8           |144       |5508.2          |9893.8   |
|BM_Railroad/weighted/8/4/0/real_time_median                  |         5|1.27936e+09|7.59505e+07|ns       |46             |144       |5403            |9412     |
|BM_Railroad/weighted/8/4/0/real_time_stddev                  |         5|4.27724e+08|1.86114e+07|ns       |10.895         |0         |971.711         |1945.29  |
|BM_Railroad/weighted/16/4/0/real_time_mean                   |         5|1.25543e+09|7.23495e+07|ns       |44.2           |144       |5008.4          |9159.4   |
|BM_Railroad/weighted/16/4/0/real_time_median                 |         5|1.18062e+09|6.85084e+07|ns       |42             |144       |4989            |8837     |
|BM_Railroad/weighted/16/4/0/real_time_stddev                 |         5|2.96302e+08|1.29581e+07|ns       |4.49444        |0         |1020.02         |1940.07  |
|BM_Railroad/weighted/1/8/0/real_time_mean                    |         5|1.72324e+09|9.02987e+07|ns       |43.4           |144       |6317            |11550    |
|BM_Railroad/weighted/1/8/0/real_time_median                  |         5|1.77457e+09|9.36893e+07|ns       |40             |144       |6668            |12299    |
|BM_Railroad/weighted/1/8/0/real_time_stddev                  |         5|2.12508e+08|7.70499e+06|ns       |6.42651        |0         |645.418         |1187.96  |
|BM_Railroad/weighted/2/8/0/real_time_mean                    |         5|1.57504e+09|8.79074e+07|ns       |53.8           |144       |5982            |10813.6  |
|BM_Railroad/weighted/2/8/0/real_time_median                  |         5|1.58794e+09|8.80973e+07|ns       |52             |144       |5917            |11078    |
|BM_Railroad/weighted/2/8/0/real_time_stddev                  |         5|1.10194e+08|7.88212e+06|ns       |9.17606        |0         |499.901         |731.867  |
|BM_Railroad/weighted/4/8/0/real_time_mean                    |         5|1.46234e+09|7.88589e+07|ns       |33.6           |144       |5661.4          |10313.6  |
|BM_Railroad/weighted/4/8/0/real_time_median                  |         5|1.45395e+09|7.94203e+07|ns       |33             |144       |6236            |10194    |
|BM_Railroad/weighted/4/8/0/real_time_stddev                  |         5|3.83633e+08|1.41297e+07|ns       |11.8448        |0         |1002.32         |1958.7   |
|BM_Railroad/weighted/8/8/0/real_time_mean                    |         5|1.44753e+09|8.09715e+07|ns       |46.6           |144       |5750.8          |10125    |
|BM_Railroad/weighted/8/8/0/real_time_median                  |         5|1.42976e+09|8.04012e+07|ns       |47             |144       |5749            |10043    |
|BM_Railroad/weighted/8/8/0/real_time_stddev                  |         5|3.65888e+08|1.2871e+07 |ns       |4.27785        |0         |960.826         |2090.27  |
|BM_Railroad/weighted/16/8/0/real_time_mean                   |         5|1.68525e+09|8.98709e+07|ns       |48.2           |144       |6365.6          |11495    |
|BM_Railroad/weighted/16/8/0/real_time_median                 |         5|1.57429e+09|9.24442e+07|ns       |49             |144       |6138            |11485    |
|BM_Railroad/weighted/16/8/0/real_time_stddev                 |         5|2.35827e+08|6.0168e+06 |ns       |6.57267        |0         |672.036         |901.545  |
|BM_Railroad/weighted/1/16/0/real_time_mean                   |         5|1.48919e+09|8.32555e+07|ns       |58.4           |144       |5485.6          |10464.4  |
|BM_Railroad/weighted/1/16/0/real_time_median                 |         5|1.41299e+09|8.6703e+07 |ns       |61             |144       |5274            |10119    |
|BM_Railroad/weighted/1/16/0/real_time_stddev                 |         5|3.19864e+08|1.28116e+07|ns       |14.6219        |0         |650.655         |1669.33  |
|BM_Railroad/weighted/2/16/0/real_time_mean                   |         5|1.46674e+09|8.11036e+07|ns       |53.2           |144       |5353.4          |10138.2  |
|BM_Railroad/weighted/2/16/0/real_time_median                 |         5| 1.7012e+09|9.31849e+07|ns       |54             |144       |5995            |11743    |
|BM_Railroad/weighted/2/16/0/real_time_stddev                 |         5|5.10216e+08|1.88647e+07|ns       |9.67988        |0         |1220.56         |2602.5   |
|BM_Railroad/weighted/4/16/0/real_time_mean                   |         5|1.63229e+09|8.64243e+07|ns       |36             |144       |6231.4          |11253.4  |
|BM_Railroad/weighted/4/16/0/real_time_median                 |         5|1.63122e+09|8.75544e+07|ns       |37             |144       |6586            |11516    |
|BM_Railroad/weighted/4/16/0/real_time_stddev                 |         5|1.88438e+08|7.29025e+06|ns       |9.05539        |0         |594.388         |1031.76  |
|BM_Railroad/weighted/8/16/0/real_time_mean                   |         5|1.48665e+09|8.3605e+07 |ns       |51.6           |144       |5579.8          |10410.4  |
|BM_Railroad/weighted/8/16/0/real_time_median                 |         5|1.46194e+09|8.11697e+07|ns       |49             |144       |5733            |10238    |
|BM_Railroad/weighted/8/16/0/real_time_stddev                 |         5|4.15261e+08|1.34278e+07|ns       |16.8167        |0         |774.428         |1923.49  |
|BM_Railroad/weighted/16/16/0/real_time_mean                  |         5|1.31778e+09|7.40747e+07|ns       |41             |144       |5451            |9401.4   |
|BM_Railroad/weighted/16/16/0/real_time_median                |         5|1.23596e+09|7.14271e+07|ns       |42             |144       |5227            |9115     |
|BM_Railroad/weighted/16/16/0/real_time_stddev                |         5|2.26772e+08|6.40974e+06|ns       |5.70088        |0         |866.772         |1061.57  |
|BM_Railroad/weighted/1/1/1/real_time_mean                    |         5|5.20719e+09|1.47527e+08|ns       |59.4           |144       |2365            |16475    |
|BM_Railroad/weighted/1/1/1/real_time_median                  |         5|5.16962e+09|1.48526e+08|ns       |56             |144       |2331            |16457    |
|BM_Railroad/weighted/1/1/1/real_time_stddev                  |         5|6.66123e+07|4.52072e+06|ns       |8.26438        |0         |58.5662         |128.587  |
|BM_Railroad/weighted/2/1/1/real_time_mean                    |         5|3.77307e+09|1.18859e+08|ns       |51.2           |144       |2101.6          |13795.8  |
|BM_Railroad/weighted/2/1/1/real_time_median                  |         5| 3.7566e+09|1.19946e+08|ns       |49             |144       |1994            |13821    |
|BM_Railroad/weighted/2/1/1/real_time_stddev                  |         5|2.72957e+08|3.42757e+06|ns       |5.26308        |0         |286.113         |299.386  |
|BM_Railroad/weighted/4/1/1/real_time_mean                    |         5|1.24096e+09|6.25346e+07|ns       |34             |144       |1041.4          |8772.8   |
|BM_Railroad/weighted/4/1/1/real_time_median                  |         5|1.23272e+09|6.24134e+07|ns       |35             |144       |1031            |8750     |
|BM_Railroad/weighted/4/1/1/real_time_stddev                  |         5| 3.3558e+07|1.24167e+06|ns       |2.34521        |0         |60.3598         |119.663  |
|BM_Railroad/weighted/8/1/1/real_time_mean                    |         5|1.30455e+09|6.50397e+07|ns       |42.6           |144       |6197.6          |9520.4   |
|BM_Railroad/weighted/8/1/1/real_time_median                  |         5|1.30483e+09|6.52704e+07|ns       |44             |144       |6649            |9594     |
|BM_Railroad/weighted/8/1/1/real_time_stddev                  |         5|3.69293e+07|2.02294e+06|ns       |9.1815         |0         |1119.88         |174.589  |
|BM_Railroad/weighted/16/1/1/real_time_mean                   |         5| 1.2666e+09|6.41452e+07|ns       |40.2           |144       |6773.2          |9529.8   |
|BM_Railroad/weighted/16/1/1/real_time_median                 |         5|1.27427e+09|6.38231e+07|ns       |42             |144       |6727            |9463     |
|BM_Railroad/weighted/16/1/1/real_time_stddev                 |         5|2.82641e+07|1.32381e+06|ns       |9.33809        |0         |97.807          |191.836  |
|BM_Railroad/weighted/1/2/1/real_time_mean                    |         5|5.15906e+09|1.50956e+08|ns       |64.4           |144       |2378.6          |16566.2  |
|BM_Railroad/weighted/1/2/1/real_time_median                  |         5|5.16182e+09|1.52763e+08|ns       |63             |144       |2356            |16566    |
|BM_Railroad/weighted/1/2/1/real_time_stddev                  |         5| 1.1506e+08|6.51167e+06|ns       |4.5607         |0         |69.0855         |156.551  |
|BM_Railroad/weighted/2/2/1/real_time_mean                    |         5|3.61928e+09|1.20257e+08|ns       |45.2           |144       |1985.2          |13862.2  |
|BM_Railroad/weighted/2/2/1/real_time_median                  |         5|3.68931e+09|1.20575e+08|ns       |49             |144       |2012            |14025    |
|BM_Railroad/weighted/2/2/1/real_time_stddev                  |         5|1.70729e+08|3.39957e+06|ns       |8.61394        |0         |79.5028         |321.889  |
|BM_Railroad/weighted/4/2/1/real_time_mean                    |         5|1.13433e+09|5.9909e+07 |ns       |32             |144       |1107            |8392.8   |
|BM_Railroad/weighted/4/2/1/real_time_median                  |         5|1.12481e+09|6.00463e+07|ns       |30             |144       |948             |8252     |
|BM_Railroad/weighted/4/2/1/real_time_stddev                  |         5|9.23484e+07|2.0901e+06 |ns       |4.41588        |0         |271.178         |280.626  |
|BM_Railroad/weighted/8/2/1/real_time_mean                    |         5|1.26853e+09|6.55353e+07|ns       |45.6           |144       |6635.8          |9391.6   |
|BM_Railroad/weighted/8/2/1/real_time_median                  |         5| 1.3177e+09|6.70967e+07|ns       |46             |144       |6741            |9602     |
|BM_Railroad/weighted/8/2/1/real_time_stddev                  |         5|1.13805e+08|4.12112e+06|ns       |7.50333        |0         |428.716         |532.337  |
|BM_Railroad/weighted/16/2/1/real_time_mean                   |         5|1.26329e+09|6.46209e+07|ns       |42             |144       |6773.6          |9428.8   |
|BM_Railroad/weighted/16/2/1/real_time_median                 |         5|1.24988e+09|6.57486e+07|ns       |45             |144       |6795            |9429     |
|BM_Railroad/weighted/16/2/1/real_time_stddev                 |         5|1.34864e+08|4.98744e+06|ns       |7.51665        |0         |540.189         |691.076  |
|BM_Railroad/weighted/1/4/1/real_time_mean                    |         5|5.14326e+09|1.46785e+08|ns       |59.8           |144       |2853            |16606.4  |
|BM_Railroad/weighted/1/4/1/real_time_median                  |         5|5.11293e+09|1.45976e+08|ns       |62             |144       |2888            |16576    |
|BM_Railroad/weighted/1/4/1/real_time_stddev                  |         5|1.04581e+08|5.29047e+06|ns       |10.5214        |0         |75.1864         |124.863  |
|BM_Railroad/weighted/2/4/1/real_time_mean                    |         5| 3.7169e+09|1.27288e+08|ns       |48.4           |144       |2251            |14326.6  |
|BM_Railroad/weighted/2/4/1/real_time_median                  |         5|3.60546e+09|1.27655e+08|ns       |48             |144       |2201            |14267    |
|BM_Railroad/weighted/2/4/1/real_time_stddev                  |         5|3.13393e+08|3.41772e+06|ns       |4.50555        |0         |289.956         |369.315  |
|BM_Railroad/weighted/4/4/1/real_time_mean                    |         5|9.59687e+08|5.78256e+07|ns       |33.4           |144       |880             |7894.6   |
|BM_Railroad/weighted/4/4/1/real_time_median                  |         5|9.89493e+08|5.90533e+07|ns       |33             |144       |821             |8085     |
|BM_Railroad/weighted/4/4/1/real_time_stddev                  |         5|1.38242e+08|4.34438e+06|ns       |3.50714        |0         |232.387         |659.993  |
|BM_Railroad/weighted/8/4/1/real_time_mean                    |         5|1.14987e+09|6.12995e+07|ns       |37.2           |144       |5413.8          |8712.2   |
|BM_Railroad/weighted/8/4/1/real_time_median                  |         5|1.26873e+09|6.30389e+07|ns       |40             |144       |4978            |8829     |
|BM_Railroad/weighted/8/4/1/real_time_stddev                  |         5|1.87054e+08|5.73438e+06|ns       |9.31128        |0         |954.25          |885.924  |
|BM_Railroad/weighted/16/4/1/real_time_mean                   |         5|9.86114e+08|5.90116e+07|ns       |34.8           |144       |5082.2          |8452.8   |
|BM_Railroad/weighted/16/4/1/real_time_median                 |         5|1.02459e+09|5.95479e+07|ns       |30             |144       |5289            |8342     |
|BM_Railroad/weighted/16/4/1/real_time_stddev                 |         5|  2.248e+08|7.11697e+06|ns       |9.62808        |0         |1346.76         |1099.71  |
|BM_Railroad/weighted/1/8/1/real_time_mean                    |         5|5.07208e+09|1.51244e+08|ns       |57.6           |144       |2790.6          |16479.4  |
|BM_Railroad/weighted/1/8/1/real_time_median                  |         5|4.98052e+09|1.52047e+08|ns       |57             |144       |2702            |16380    |
|BM_Railroad/weighted/1/8/1/real_time_stddev                  |         5| 2.3579e+08|4.62378e+06|ns       |9.20869        |0         |135.867         |163.548  |
|BM_Railroad/weighted/2/8/1/real_time_mean                    |         5|3.80205e+09|1.29303e+08|ns       |53.4           |144       |2530            |14641.8  |
|BM_Railroad/weighted/2/8/1/real_time_median                  |         5|3.68224e+09|1.26207e+08|ns       |53             |144       |2370            |14400    |
|BM_Railroad/weighted/2/8/1/real_time_stddev                  |         5|2.95894e+08|5.24093e+06|ns       |3.20936        |0         |377.646         |527.857  |
|BM_Railroad/weighted/4/8/1/real_time_mean                    |         5|7.56423e+08|5.21652e+07|ns       |28.4           |144       |774             |6758.6   |
|BM_Railroad/weighted/4/8/1/real_time_median                  |         5|6.79107e+08|4.87253e+07|ns       |27             |144       |646             |6460     |
|BM_Railroad/weighted/4/8/1/real_time_stddev                  |         5|2.34572e+08|8.79602e+06|ns       |3.04959        |0         |459.911         |1557.39  |
|BM_Railroad/weighted/8/8/1/real_time_mean                    |         5|1.21283e+09|6.57866e+07|ns       |37.2           |144       |5961.8          |9161.8   |
|BM_Railroad/weighted/8/8/1/real_time_median                  |         5|1.23086e+09|6.38199e+07|ns       |39             |144       |6003            |8834     |
|BM_Railroad/weighted/8/8/1/real_time_stddev                  |         5|1.44749e+08|6.66693e+06|ns       |5.06952        |0         |833.91          |948.102  |
|BM_Railroad/weighted/16/8/1/real_time_mean                   |         5|7.19754e+08|4.91166e+07|ns       |37.2           |144       |3875.8          |6462.2   |
|BM_Railroad/weighted/16/8/1/real_time_median                 |         5|7.07861e+08|5.00953e+07|ns       |40             |144       |3686            |6497     |
|BM_Railroad/weighted/16/8/1/real_time_stddev                 |         5|1.15102e+08|4.90886e+06|ns       |8.64292        |0         |637.559         |741.677  |
|BM_Railroad/weighted/1/16/1/real_time_mean                   |         5|5.09354e+09|1.52243e+08|ns       |58.8           |144       |2770.8          |16546.4  |
|BM_Railroad/weighted/1/16/1/real_time_median                 |         5|5.11405e+09|1.51002e+08|ns       |60             |144       |2779            |16615    |
|BM_Railroad/weighted/1/16/1/real_time_stddev                 |         5|1.25034e+08|4.30437e+06|ns       |5.76194        |0         |66.556          |162.534  |
|BM_Railroad/weighted/2/16/1/real_time_mean                   |         5|3.87433e+09|1.29773e+08|ns       |46             |144       |2619.8          |14536    |
|BM_Railroad/weighted/2/16/1/real_time_median                 |         5|3.75031e+09|1.27752e+08|ns       |46             |144       |2477            |14589    |
|BM_Railroad/weighted/2/16/1/real_time_stddev                 |         5|4.74203e+08|5.49092e+06|ns       |5.61249        |0         |399.248         |370.375  |
|BM_Railroad/weighted/4/16/1/real_time_mean                   |         5|8.69619e+08|5.57928e+07|ns       |31             |144       |959.4           |7164     |
|BM_Railroad/weighted/4/16/1/real_time_median                 |         5|6.40966e+08|4.77165e+07|ns       |29             |144       |567             |5838     |
|BM_Railroad/weighted/4/16/1/real_time_stddev                 |         5|3.46321e+08|1.24744e+07|ns       |3.67423        |0         |583.234         |1920.99  |
|BM_Railroad/weighted/8/16/1/real_time_mean                   |         5|8.34591e+08|5.47235e+07|ns       |40.6           |144       |4412.2          |7233.6   |
|BM_Railroad/weighted/8/16/1/real_time_median                 |         5|7.34939e+08|5.55449e+07|ns       |42             |144       |4135            |7068     |
|BM_Railroad/weighted/8/16/1/real_time_stddev                 |         5|2.22517e+08|7.96012e+06|ns       |14.4499        |0         |1195.01         |1129.36  |
|BM_Railroad/weighted/16/16/1/real_time_mean                  |         5|7.57713e+08|5.13131e+07|ns       |33.6           |144       |3666.6          |6590.2   |
|BM_Railroad/weighted/16/16/1/real_time_median                |         5|6.67422e+08|4.97646e+07|ns       |40             |144       |3964            |6243     |
|BM_Railroad/weighted/16/16/1/real_time_stddev                |         5|4.98697e+08|2.02754e+07|ns       |11.6103        |0         |2335.75         |3121.03  |
|BM_Railroad/weighted/1/1/2/real_time_mean                    |         5|6.31115e+09|1.58836e+08|ns       |54.6           |144       |2871.2          |17698.6  |
|BM_Railroad/weighted/1/1/2/real_time_median                  |         5|6.35234e+09|1.57891e+08|ns       |54             |144       |2889            |17748    |
|BM_Railroad/weighted/1/1/2/real_time_stddev                  |         5|1.15346e+08|3.17324e+06|ns       |5.41295        |0         |52.2082         |98.8372  |
|BM_Railroad/weighted/2/1/2/real_time_mean                    |         5|5.17016e+09|1.55701e+08|ns       |61.8           |144       |2304.6          |16314.6  |
|BM_Railroad/weighted/2/1/2/real_time_median                  |         5|5.16559e+09|1.55257e+08|ns       |61             |144       |2313            |16308    |
|BM_Railroad/weighted/2/1/2/real_time_stddev                  |         5|7.73419e+07|2.63016e+06|ns       |3.83406        |0         |40.7958         |66.8192  |
|BM_Railroad/weighted/4/1/2/real_time_mean                    |         5|3.86899e+09|1.24276e+08|ns       |45.4           |144       |2059.6          |13875.2  |
|BM_Railroad/weighted/4/1/2/real_time_median                  |         5|3.82849e+09|1.24288e+08|ns       |49             |144       |2050            |13779    |
|BM_Railroad/weighted/4/1/2/real_time_stddev                  |         5|1.78641e+08|3.66861e+06|ns       |8.32466        |0         |59.6515         |208.738  |
|BM_Railroad/weighted/8/1/2/real_time_mean                    |         5|1.42389e+09|6.68973e+07|ns       |37.2           |144       |1248            |9142.6   |
|BM_Railroad/weighted/8/1/2/real_time_median                  |         5|1.42085e+09|6.67917e+07|ns       |39             |144       |1252            |9155     |
|BM_Railroad/weighted/8/1/2/real_time_stddev                  |         5|3.43069e+07|2.0765e+06 |ns       |3.27109        |0         |23.7592         |192.952  |
|BM_Railroad/weighted/16/1/2/real_time_mean                   |         5|1.33788e+09|6.77773e+07|ns       |39.4           |144       |6862.4          |9606.4   |
|BM_Railroad/weighted/16/1/2/real_time_median                 |         5|1.33496e+09|6.69403e+07|ns       |37             |144       |6858            |9604     |
|BM_Railroad/weighted/16/1/2/real_time_stddev                 |         5|1.01849e+07|2.46412e+06|ns       |3.91152        |0         |56.7345         |28.8149  |
|BM_Railroad/weighted/1/2/2/real_time_mean                    |         5|6.27258e+09|1.64402e+08|ns       |65.8           |144       |2785.6          |17648    |
|BM_Railroad/weighted/1/2/2/real_time_median                  |         5|6.17917e+09|1.63879e+08|ns       |56             |144       |2758            |17607    |
|BM_Railroad/weighted/1/2/2/real_time_stddev                  |         5|1.52406e+08|2.64335e+06|ns       |26.4235        |0         |106.688         |95.9818  |
|BM_Railroad/weighted/2/2/2/real_time_mean                    |         5|5.38592e+09|1.57531e+08|ns       |63.4           |144       |2462.2          |16542.2  |
|BM_Railroad/weighted/2/2/2/real_time_median                  |         5|5.34057e+09|1.60904e+08|ns       |66             |144       |2398            |16569    |
|BM_Railroad/weighted/2/2/2/real_time_stddev                  |         5|1.63788e+08|5.22887e+06|ns       |7.30068        |0         |135.158         |172.763  |
|BM_Railroad/weighted/4/2/2/real_time_mean                    |         5|3.68829e+09|1.24594e+08|ns       |49.4           |144       |1986.4          |13626.4  |
|BM_Railroad/weighted/4/2/2/real_time_median                  |         5|3.66505e+09|1.22059e+08|ns       |47             |144       |1958            |13579    |
|BM_Railroad/weighted/4/2/2/real_time_stddev                  |         5|1.11068e+08|5.18926e+06|ns       |10.5024        |0         |96.1369         |141.555  |
|BM_Railroad/weighted/8/2/2/real_time_mean                    |         5| 1.4096e+09|6.77241e+07|ns       |39             |144       |1223.8          |9133     |
|BM_Railroad/weighted/8/2/2/real_time_median                  |         5|1.43291e+09|6.84485e+07|ns       |41             |144       |1296            |9231     |
|BM_Railroad/weighted/8/2/2/real_time_stddev                  |         5|8.74941e+07|2.40631e+06|ns       |5.52268        |0         |137.398         |267.934  |
|BM_Railroad/weighted/16/2/2/real_time_mean                   |         5|1.33123e+09|7.0578e+07 |ns       |43.6           |144       |6754.2          |9572.8   |
|BM_Railroad/weighted/16/2/2/real_time_median                 |         5|1.32201e+09|6.85514e+07|ns       |41             |144       |6754            |9556     |
|BM_Railroad/weighted/16/2/2/real_time_stddev                 |         5| 2.4381e+07|4.15128e+06|ns       |7.79744        |0         |72.7338         |85.9517  |
|BM_Railroad/weighted/1/4/2/real_time_mean                    |         5|6.09429e+09|1.64552e+08|ns       |60.8           |144       |2771.4          |17589    |
|BM_Railroad/weighted/1/4/2/real_time_median                  |         5|6.10987e+09|1.66588e+08|ns       |57             |144       |2761            |17573    |
|BM_Railroad/weighted/1/4/2/real_time_stddev                  |         5|3.44783e+07|4.29158e+06|ns       |6.26099        |0         |30.6562         |28.0179  |
|BM_Railroad/weighted/2/4/2/real_time_mean                    |         5| 5.2898e+09|1.57136e+08|ns       |60             |144       |2472.6          |16538    |
|BM_Railroad/weighted/2/4/2/real_time_median                  |         5|5.10879e+09|1.5419e+08 |ns       |60             |144       |2383            |16367    |
|BM_Railroad/weighted/2/4/2/real_time_stddev                  |         5|3.13216e+08|6.09292e+06|ns       |7.54983        |0         |282.417         |339.522  |
|BM_Railroad/weighted/4/4/2/real_time_mean                    |         5|3.79322e+09|1.27793e+08|ns       |49.6           |144       |2099.2          |14068.4  |
|BM_Railroad/weighted/4/4/2/real_time_median                  |         5|3.81009e+09|1.26305e+08|ns       |49             |144       |2089            |14116    |
|BM_Railroad/weighted/4/4/2/real_time_stddev                  |         5|7.93106e+07|3.81969e+06|ns       |15.9937        |0         |56.8964         |98.1901  |
|BM_Railroad/weighted/8/4/2/real_time_mean                    |         5|1.26606e+09|6.62086e+07|ns       |37.2           |144       |995.4           |8766.4   |
|BM_Railroad/weighted/8/4/2/real_time_median                  |         5|1.21356e+09|6.514e+07  |ns       |35             |144       |934             |8450     |
|BM_Railroad/weighted/8/4/2/real_time_stddev                  |         5|1.17103e+08|3.68761e+06|ns       |4.49444        |0         |131.533         |510.367  |
|BM_Railroad/weighted/16/4/2/real_time_mean                   |         5|1.26829e+09|6.62685e+07|ns       |41.8           |144       |6548            |9213.6   |
|BM_Railroad/weighted/16/4/2/real_time_median                 |         5|1.26743e+09|6.44251e+07|ns       |40             |144       |6337            |8958     |
|BM_Railroad/weighted/16/4/2/real_time_stddev                 |         5| 9.0057e+07|3.34328e+06|ns       |5.1672         |0         |413.002         |406.991  |
|BM_Railroad/weighted/1/8/2/real_time_mean                    |         5|6.05269e+09|1.65656e+08|ns       |60.6           |144       |3250.2          |17630    |
|BM_Railroad/weighted/1/8/2/real_time_median                  |         5|6.02062e+09|1.69564e+08|ns       |59             |144       |3230            |17610    |
|BM_Railroad/weighted/1/8/2/real_time_stddev                  |         5|1.29968e+08|6.09684e+06|ns       |5.68331        |0         |80.1761         |45.5577  |
|BM_Railroad/weighted/2/8/2/real_time_mean                    |         5|5.20394e+09|1.58328e+08|ns       |66.6           |144       |2830.4          |16597    |
|BM_Railroad/weighted/2/8/2/real_time_median                  |         5| 5.1962e+09|1.57435e+08|ns       |67             |144       |2815            |16612    |
|BM_Railroad/weighted/2/8/2/real_time_stddev                  |         5|1.09309e+08|2.81331e+06|ns       |3.20936        |0         |73.5275         |173.029  |
|BM_Railroad/weighted/4/8/2/real_time_mean                    |         5| 3.7551e+09|1.29557e+08|ns       |45             |144       |2214.8          |14260.8  |
|BM_Railroad/weighted/4/8/2/real_time_median                  |         5| 3.7631e+09|1.29899e+08|ns       |47             |144       |2180            |14245    |
|BM_Railroad/weighted/4/8/2/real_time_stddev                  |         5|2.65526e+08|3.29788e+06|ns       |6.67083        |0         |229.928         |383.366  |
|BM_Railroad/weighted/8/8/2/real_time_mean                    |         5| 1.1209e+09|6.465e+07  |ns       |32.2           |144       |1059.2          |8357.2   |
|BM_Railroad/weighted/8/8/2/real_time_median                  |         5|1.09692e+09|6.52748e+07|ns       |32             |144       |1005            |8316     |
|BM_Railroad/weighted/8/8/2/real_time_stddev                  |         5|1.15099e+08|3.56616e+06|ns       |2.48998        |0         |205.449         |444.438  |
|BM_Railroad/weighted/16/8/2/real_time_mean                   |         5|1.18637e+09|6.59355e+07|ns       |32.6           |144       |5856.4          |8782.2   |
|BM_Railroad/weighted/16/8/2/real_time_median                 |         5|1.28493e+09|6.92018e+07|ns       |26             |144       |6421            |9207     |
|BM_Railroad/weighted/16/8/2/real_time_stddev                 |         5|2.93377e+08|1.29682e+07|ns       |11.393         |0         |1396.82         |1674.81  |
|BM_Railroad/weighted/1/16/2/real_time_mean                   |         5|6.08741e+09|1.70667e+08|ns       |76             |144       |3245.6          |17654.8  |
|BM_Railroad/weighted/1/16/2/real_time_median                 |         5| 6.1191e+09|1.73926e+08|ns       |69             |144       |3287            |17606    |
|BM_Railroad/weighted/1/16/2/real_time_stddev                 |         5| 1.4531e+08|8.82884e+06|ns       |21.7141        |0         |69.2914         |80.4717  |
|BM_Railroad/weighted/2/16/2/real_time_mean                   |         5|5.05611e+09|1.58292e+08|ns       |62.4           |144       |2737.2          |16480.6  |
|BM_Railroad/weighted/2/16/2/real_time_median                 |         5|4.99796e+09|1.57565e+08|ns       |64             |144       |2703            |16407    |
|BM_Railroad/weighted/2/16/2/real_time_stddev                 |         5|1.21753e+08|3.79336e+06|ns       |6.65582        |0         |62.9023         |179.244  |
|BM_Railroad/weighted/4/16/2/real_time_mean                   |         5|3.95903e+09|1.35292e+08|ns       |47.8           |144       |2544.2          |14604.8  |
|BM_Railroad/weighted/4/16/2/real_time_median                 |         5|3.93525e+09|1.34673e+08|ns       |47             |144       |2490            |14546    |
|BM_Railroad/weighted/4/16/2/real_time_stddev                 |         5| 1.7161e+08|1.99323e+06|ns       |1.92354        |0         |221.712         |212.44   |
|BM_Railroad/weighted/8/16/2/real_time_mean                   |         5|9.49306e+08|6.05568e+07|ns       |28.2           |144       |932             |7729.4   |
|BM_Railroad/weighted/8/16/2/real_time_median                 |         5|9.37535e+08|6.01553e+07|ns       |26             |144       |935             |7788     |
|BM_Railroad/weighted/8/16/2/real_time_stddev                 |         5|2.26427e+08|9.67753e+06|ns       |3.96232        |0         |262.676         |1315.25  |
|BM_Railroad/weighted/16/16/2/real_time_mean                  |         5|9.75119e+08|6.09162e+07|ns       |38.4           |144       |4792.6          |7968.4   |
|BM_Railroad/weighted/16/16/2/real_time_median                |         5|7.99443e+08|5.37816e+07|ns       |34             |144       |3939            |6850     |
|BM_Railroad/weighted/16/16/2/real_time_stddev                |         5|3.63986e+08|1.5763e+07 |ns       |7.23187        |0         |1689.86         |2216.99  |
|BM_Railroad/scaled/1/1/0/real_time_mean                      |         5|1.26354e+09|8.18112e+07|ns       |67.2           |144       |5170.2          |9073.2   |
|BM_Railroad/scaled/1/1/0/real_time_median                    |         5|9.68674e+08|7.30247e+07|ns       |72             |144       |3683            |8155     |
|BM_Railroad/scaled/1/1/0/real_time_stddev                    |         5|7.92791e+08|3.17408e+07|ns       |11.1221        |0         |3079.95         |3285.34  |
|BM_Railroad/scaled/2/1/0/real_time_mean                      |         5| 9.2873e+08|5.97659e+07|ns       |41.8           |144       |4842            |8040     |
|BM_Railroad/scaled/2/1/0/real_time_median                    |         5|1.03354e+09|6.22525e+07|ns       |43             |144       |5857            |8513     |
|BM_Railroad/scaled/2/1/0/real_time_stddev                    |         5|2.34125e+08|7.44877e+06|ns       |17.9639        |0         |1685.36         |1145.12  |
|BM_Railroad/scaled/4/1/0/real_time_mean                      |         5|6.09223e+09|2.18519e+08|ns       |57.8           |144       |19585           |30087.4  |
|BM_Railroad/scaled/4/1/0/real_time_median                    |         5|6.46024e+09|2.20997e+08|ns       |50             |144       |20673           |31980    |
|BM_Railroad/scaled/4/1/0/real_time_stddev                    |         5|9.04446e+08|2.93898e+07|ns       |14.7885        |0         |1934.96         |3286.77  |
|BM_Railroad/scaled/8/1/0/real_time_mean                      |         5|5.27508e+10|6.9328e+08 |ns       |46.4           |144       |56875.8         |94161.2  |
|BM_Railroad/scaled/8/1/0/real_time_median                    |         5|5.29207e+10|6.67531e+08|ns       |43             |144       |51178           |85765    |
|BM_Railroad/scaled/8/1/0/real_time_stddev                    |         5|9.31031e+09|1.19172e+08|ns       |12.5419        |0         |8897.38         |13973.8  |
|BM_Railroad/scaled/1/2/0/real_time_mean                      |         5|2.15698e+09|1.17618e+08|ns       |32.8           |144       |7962.6          |12387.6  |
|BM_Railroad/scaled/1/2/0/real_time_median                    |         5| 2.5754e+09|1.22901e+08|ns       |33             |144       |7815            |14053    |
|BM_Railroad/scaled/1/2/0/real_time_stddev                    |         5|7.63583e+08|3.69771e+07|ns       |8.28855        |0         |2627.53         |2543.07  |
|BM_Railroad/scaled/2/2/0/real_time_mean                      |         5|1.18475e+09|6.91496e+07|ns       |43.8           |144       |5960.8          |9098.6   |
|BM_Railroad/scaled/2/2/0/real_time_median                    |         5|1.20581e+09|6.73616e+07|ns       |40             |144       |5927            |9044     |
|BM_Railroad/scaled/2/2/0/real_time_stddev                    |         5| 7.3845e+07|4.94074e+06|ns       |8.81476        |0         |459.96          |634.635  |
|BM_Railroad/scaled/4/2/0/real_time_mean                      |         5|7.60313e+09|2.20677e+08|ns       |57.8           |144       |21730           |32273.8  |
|BM_Railroad/scaled/4/2/0/real_time_median                    |         5|7.60383e+09|2.20464e+08|ns       |52             |144       |21707           |32206    |
|BM_Railroad/scaled/4/2/0/real_time_stddev                    |         5|6.86726e+07|3.62662e+06|ns       |15.3199        |0         |149.148         |270.07   |
|BM_Railroad/scaled/8/2/0/real_time_mean                      |         5|6.93127e+10|7.85792e+08|ns       |45             |144       |65242           |104358   |
|BM_Railroad/scaled/8/2/0/real_time_median                    |         5|6.86166e+10|8.20299e+08|ns       |46             |144       |67860           |107291   |
|BM_Railroad/scaled/8/2/0/real_time_stddev                    |         5|5.46912e+09|8.0428e+07 |ns       |13.1149        |0         |6997.5          |10261.3  |
|BM_Railroad/scaled/1/4/0/real_time_mean                      |         5|  3.739e+09|1.62169e+08|ns       |55.8           |144       |11560.2         |20482.2  |
|BM_Railroad/scaled/1/4/0/real_time_median                    |         5|4.57709e+09|1.77576e+08|ns       |57             |144       |13184           |22872    |
|BM_Railroad/scaled/1/4/0/real_time_stddev                    |         5|1.28894e+09|4.05393e+07|ns       |9.44458        |0         |3276.79         |5791.71  |
|BM_Railroad/scaled/2/4/0/real_time_mean                      |         5|3.32633e+09|1.48641e+08|ns       |54.4           |144       |10500.8         |20109.4  |
|BM_Railroad/scaled/2/4/0/real_time_median                    |         5|3.33738e+09|1.44405e+08|ns       |46             |144       |9448            |19513    |
|BM_Railroad/scaled/2/4/0/real_time_stddev                    |         5|5.93318e+08|1.36435e+07|ns       |14.3631        |0         |2788.61         |1819.08  |
|BM_Railroad/scaled/4/4/0/real_time_mean                      |         5|1.17033e+10|2.27827e+08|ns       |52             |144       |22401           |32045.6  |
|BM_Railroad/scaled/4/4/0/real_time_median                    |         5|1.17079e+10|2.28689e+08|ns       |45             |144       |22395           |32197    |
|BM_Railroad/scaled/4/4/0/real_time_stddev                    |         5|3.73977e+08|4.47851e+06|ns       |16.3095        |0         |208.992         |579.437  |
|BM_Railroad/scaled/8/4/0/real_time_mean                      |         5|1.32012e+11|8.90358e+08|ns       |62             |144       |73244.4         |111293   |
|BM_Railroad/scaled/8/4/0/real_time_median                    |         5|1.33451e+11|8.9077e+08 |ns       |63             |144       |73107           |110833   |
|BM_Railroad/scaled/8/4/0/real_time_stddev                    |         5|2.45968e+09|2.02079e+07|ns       |7.38241        |0         |941.059         |1598.32  |
|BM_Railroad/scaled/1/8/0/real_time_mean                      |         5|2.63235e+10|6.36771e+08|ns       |56.6           |144       |36774.4         |68425    |
|BM_Railroad/scaled/1/8/0/real_time_median                    |         5|2.19945e+10|4.99894e+08|ns       |62             |144       |34548           |64342    |
|BM_Railroad/scaled/1/8/0/real_time_stddev                    |         5|2.42658e+10|5.05539e+08|ns       |16.7571        |0         |23983.7         |34869.7  |
|BM_Railroad/scaled/2/8/0/real_time_mean                      |         5|2.23205e+10|4.80106e+08|ns       |66.6           |144       |33128.6         |62917.8  |
|BM_Railroad/scaled/2/8/0/real_time_median                    |         5|2.60242e+10|4.9886e+08 |ns       |69             |144       |37262           |65010    |
|BM_Railroad/scaled/2/8/0/real_time_stddev                    |         5|6.19348e+09|5.63112e+07|ns       |15.8051        |0         |7459.04         |6505.69  |
|BM_Railroad/scaled/4/8/0/real_time_mean                      |         5|7.32205e+10|6.92979e+08|ns       |61.8           |144       |54594.8         |87733.2  |
|BM_Railroad/scaled/4/8/0/real_time_median                    |         5| 7.3146e+10|7.02075e+08|ns       |53             |144       |56007           |88432    |
|BM_Railroad/scaled/4/8/0/real_time_stddev                    |         5|8.76011e+08|2.53094e+07|ns       |17.7679        |0         |3427.33         |2322.55  |
|BM_Railroad/scaled/8/8/0/real_time_mean                      |         5|3.65405e+11|9.10148e+08|ns       |41.6           |144       |76198.2         |111065   |
|BM_Railroad/scaled/8/8/0/real_time_median                    |         5|3.69047e+11|8.89687e+08|ns       |40             |144       |75999           |110176   |
|BM_Railroad/scaled/8/8/0/real_time_stddev                    |         5|3.31063e+10|4.23977e+07|ns       |6.22896        |0         |696.272         |1884.78  |
|BM_Railroad/scaled/1/1/1/real_time_mean                      |         5|1.44601e+11|2.88931e+09|ns       |41.2           |832       |104666          |269284   |
|BM_Railroad/scaled/1/1/1/real_time_median                    |         5|5.05306e+10|1.41336e+09|ns       |40             |832       |61700           |167176   |
|BM_Railroad/scaled/1/1/1/real_time_stddev                    |         5|2.32468e+11|3.25393e+09|ns       |11.4543        |0         |95847.9         |305910   |
|BM_Railroad/scaled/2/1/1/real_time_mean                      |         5| 2.0126e+13|4.65311e+09|ns       |113.6          |832       |347796          |469938   |
|BM_Railroad/scaled/2/1/1/real_time_median                    |         5|2.01613e+13|4.64667e+09|ns       |109            |832       |348265          |467478   |
|BM_Railroad/scaled/2/1/1/real_time_stddev                    |         5|3.74156e+11|2.78815e+08|ns       |40.7284        |0         |16562.1         |24114.8  |
|BM_Railroad/scaled/1/2/1/real_time_mean                      |         5|3.29889e+11|2.49855e+09|ns       |57.6           |832       |131356          |215700   |
|BM_Railroad/scaled/1/2/1/real_time_median                    |         5|3.96356e+11|3.01451e+09|ns       |48             |832       |173230          |268657   |
|BM_Railroad/scaled/1/2/1/real_time_stddev                    |         5|3.15118e+11|1.56572e+09|ns       |28.2365        |0         |95241.3         |149469   |

