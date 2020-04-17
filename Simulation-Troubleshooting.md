## Debugging simulation failures

In the results_up##.csv file there is a column named `job_id`. If you are looking to debug a particular simulation, find the row for simulation you want and note the job id. That will tell you which archive file your simulation results is in. Inside the `results/simulation_output` directory there are a number of files named `simulations_job#.tar.gz`. Find the one corresponding to the job id you noted. You can extract the folder for the simulation in question with the following `tar` command:

```bash
tar xvzf simulations_job1.tar.gz up00/bldg0000002
```

Which would extract the baseline (`upgrade = 0`) simulation for `building_id = 2` ran with `job_id = 1`. Change the numbers to get simulation results you are specifically looking for. 

The best first file to look at is the OpenStudio output. It has the following names:

- on Eagle: `singularity_output.log`
- on AWS: `os_stdout.log`
- on Local Docker: `docker_output.log`

(Yes, we should probably change that so they all output a file with the same name.)

Search for the word "error" (case insensitive) in that file to get some guidance about what went wrong. 