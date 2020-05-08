## Eagle Workflow Troubleshooting

### Optimizing YML for simulation time

- *Wall Time* under 4 hours keeps you in **short** nodes, which might get you scheduled sooner (depends upon how busy eagle short nodes are versus the regular nodes) and be done quicker.
- Wall Time over 48 hours moves you to **long** nodes. Visit the [HPC website](https://www.nrel.gov/hpc/eagle-job-partitions-scheduling.html) for canonical info.

`n_sims_per_job  = (n_datapoints * number_of_upgrades) / n_jobs`

- `n_datapoints` is number of buildings left after downselect
- `n_jobs` is number of Eagle nodes
- `36` is the number of processor cores in each node

`walltime = math.ceil(n_sims_per_job / 36) * minutes_per_sim`

- MF homes take **much** longer than SF homes. 2 minutes_per_sim is appropriate for SF, 30 minutes_per_sim is appropriate for MF

Largest n_datapoint that guarantees not exceeding the walltime:

`n_datapoints =  floor(walltime / minutes_per_sim) * (n_jobs * 36) / number_of_upgrades `
