# Possible Benchmark Scenarios

### Knobs in system:
- partition size: `1, 10, 100, 1.000, 10.000, 100.000, 1.000.000`
- quorum: `W|R --> N|1,  N/2|N/2,  3/4N|1/4N,  ...`
- quorum: `forward to N, forward to W+c (R+c), forward to W (R)`

### Workloads
- insert only
- read only
- mixed `INSERT%|READ%|UPDATE% --> 50|50|0, 33|33|33,  10|60|30,  ...`

### Query threads
- `1, 10, 50, 100, 200?`

### Number of Datastores
- `1, 2, 5, 10, 50, 100, 200?`
