## Eagle Workflow Troubleshooting

### Optimizing YML for simulation time

*Wall Time* under 4:00 keeps you in **short** nodes, which means you are more likely to get scheduled sooner and be done quicker.

`wall_time` = minutes_per_sim * ceiling(n_datapoints / (36 * n_jobs))
- `n_datapoints` = after downselect * number of upgrades (roughly; assuming the upgrades apply to all the buildings)

MF homes take **much** longer than SF homes. 2 minutes_per_sim is appropriate for SF, 30 minutes_per_sim is appropriate for MF