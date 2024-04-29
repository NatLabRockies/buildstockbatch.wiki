# Down.

Last Update: 11:34 AM, April 29, 2024.   
Last Update by: Rajendra Adhikari

Fails with PermissionError: [Errno 13] Permission denied: '/tmp/scratch/3480854'

There was a recent [change in HPC](https://nrel.github.io/HPC/Documentation/Systems/Kestrel/kestrel_release_notes/) about handling of /tmp/scratch/ and it is preventing BSB from accessing the tempdir. We are trying to resolve the issue.
