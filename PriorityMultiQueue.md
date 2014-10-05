The PriorityMultiQueue is a custom queue implementation for the Event subsystem. Compared to the STL PriorityQueue implementation, it is much more performant. The table below represents the execution time (in ms) for X number of random queue actions: `enqueue`, `dequeue`, `clear`.

| Implementation | 10 | 100 | 1000 | 10000 | 100000 | 1000000 | 10000000 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| STL PriorityQueue | 0.1 | 1.4 | 11.6 | 110 | 1128.2 | 11428.7 | 106599 |
| Ocular PriorityMultiQueue | <0.1 | 0.1 | 0.5 | 4.4 | 46.7 | 472.4 | 4427.2 |

As you can see, at the upper range of ten million random (but identical) actions, the STL implementation takes approximately 106 seconds, while the Ocular implementation takes only approximately 4 seconds.

Note: the PriorityMultiQueue had an individual queue cache size of 5096, which was much larger than needed for the tests.