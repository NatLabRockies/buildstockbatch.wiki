## Eagle Workflow Troubleshooting

### Optimizing YML for simulation time

#### Wall Time thresholds:

- <= 4 hours: **Short** nodes, which might get you scheduled sooner (depends upon how busy eagle short nodes are versus the regular nodes) and be done quicker.
- <= 48 hours: **Standard** nodes
- <= 240 hours: **Long** nodes.

No run is allowed to take more than 240 hours Wall Time. Visit the [HPC website](https://www.nrel.gov/hpc/eagle-job-partitions-scheduling.html) for canonical info, such as _max nodes/user_.

- `n_datapoints` is number of buildings left after downselect
- `n_jobs` is number of Eagle nodes
- `36` is the number of processor cores in each node
- MF homes take **much** longer than SF homes. 2 minutes_per_sim is appropriate for SF, 30 minutes_per_sim is appropriate for MF

#### Calculating AU usage:

AUs = 3 * ((n_datapoints * n_upgrades * minutes_per_sim) / (cores_per_node * minutes_per_hour) + sampling.time +  (postprocessing.time * (postprocessing.n_workers + 1) / minutes_per_hour))

#### Calculating WallTime:

`walltime(hours) = math.ceil((n_datapoints * n_upgrades * minutes_per_sim) / (n_jobs * minutes_per_hour * cores_per_node))`

#### Largest `n_datapoints` to not exceed a given WallTime:

`n_datapoints =  math.floor((walltime(hours) * minutes_per_hour * cores_per_node * n_jobs) / (minutes_per_sim * number_of_upgrades))`

#### Largest `n_jobs` to not exceed a given WallTime:

`n_jobs = math.floor((n_datapoints * n_upgrades * minutes_per_sim) / (walltime(hours) * minutes_per_hour * cores_per_node))`