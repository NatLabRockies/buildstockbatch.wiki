## Eagle Workflow Troubleshooting

### Optimizing YML for simulation time

*Wall Time* under 4:00 keeps you in **short** nodes, which might get you scheduled sooner (depends upon how busy eagle short nodes are versus the regular nodes) and be done quicker.

`n_sims_per_job  = (n_datapoints * number_of_upgrades) / n_jobs`

`n_datapoints` is number of buildings left after downselect

`walltime = math.ceil(n_sims_per_job / 36) * minutes_per_sim`

`walltime = math.ceil((n_datapoints) / (n_jobs` * 36)) * minutes_per_sim`


Largest n_datapoint that gurantees not exceeding the walltime:

`n_datapoints =  floor(walltime / minutes_per_sim) * (n_jobs * 36) / number_of_upgrades `

MF homes take **much** longer than SF homes. 2 minutes_per_sim is appropriate for SF, 30 minutes_per_sim is appropriate for MF