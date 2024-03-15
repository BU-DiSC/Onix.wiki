| Dates | Progress | 
| ------|----------|
| 6 - 13 Sep | <ul> <li>Literature review </li> <li> Data generator</li></ul> |
| 13 - 20 Sep | Working to build the interface |
| 20 - 27 Sep | Grace Hopper Conference |
| 27 Sep - 4 Oct | <ul><li>Dynamic/live graphs from performance metrics</li><li>Separate thread to continuously listen for tuning parameters</li></ul> |
| 4 - 11 Oct | <ul><li>CMakeLists</li><li>tie the pipeline together</li><li>code cleanup</li></ul> |
| 11 - 18 Oct | separate the tuning thread and workload thread |
| 18 - 25 Oct | shared memory - for IPC between tuning interface and tuning params processes |
| 25 Oct - 1 Nov | establish IPC between tuning_params.cc(tune rocksdb) and calculating_params.py(output from mlos) - used named pipes|
| 1 - 8 Nov | <ul><li>Performance Graph correction</li><li>Workload modification</li><li>Integrate MLOS</li><li>Draft Thesis Proposal</li></ul>|
| 8 - 15 Nov | <ul><li>Establish communication between tune parameters and MLOS to signal tuning complete</li><li>performance_graph modification</li><li>Reduce Range workload</li></ul>|
| 15 - 22 Nov | Restart workload in case of bad values for parameters|
| 22 - 29 Nov | Thanksgiving Recess|
| 29 Nov - 6 Dec | Handle background jobs when restarting the database because of bad values</li>|
| Final Exams + Winter break | |
| 11 - 18 Jan| Restructure pipeline to handle intermittent failures during db restart |
| 18 - 25 Jan| Add multiple tuning parameters |
| 25 Jan - 1 Feb| Integrate different parameter types - Numeric, Categorical, Float |
| 1 - 8 Feb| Bug fixes(dtype bug fix for pandas) |
| 8 - 15 Feb| Setup project on Artemis machine |
| 15 - 22 Feb| <ul><li>Bug Fix - write stalls</li><li>Run basic experiments</li> |
| 22 - 29 Feb| Experiments - continued |
| 29 Feb - 7 Mar| <ul><li>separate dynamic option setting via Options API and DbOptions API</li><li>Experiments(continued) - <ul><li>add evaluation phase</li><li>why do restarts happen?<li>throughput metrics</li></ul></li></ul> |
| 7 - 14 Mar| <ul><li>change problem to maximize throughput</li><li>debug negative compaction score</li> |

[Full Progress Report](https://docs.google.com/document/d/1xlw4vqMFuNIrLcTh5R1A1dY35MMmsIbuiH69eMypCFg/edit?usp=sharing)

[Thesis Draft](https://docs.google.com/document/d/1emunjPKfByv4DlyC0PTZnGm1ST3wQIBNwaRw_krf64s/edit?usp=sharing)

