The PriorityMultiQueue is a custom queue implementation for the Event subsystem. Compared to the STL PriorityQueue implementation, it is much more performant. The table below represents the execution time (in ms) for X number of random queue actions: `enqueue`, `dequeue`, `clear`.

| Implementation | 10 | 100 | 1000 | 10000 | 100000 | 1000000 | 10000000 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| STL PriorityQueue | 0.1 | 1.4 | 11.6 | 110 | 1128.2 | 11428.7 | 106599 |
| Ocular PriorityMultiQueue | <0.1 | 0.1 | 0.5 | 4.4 | 46.7 | 472.4 | 4427.2 |

As you can see, at the upper range of ten million random (but identical) actions, the STL implementation takes approximately 106 seconds, while the Ocular implementation takes only approximately 4 seconds.

Note: the PriorityMultiQueue had an individual queue cache size of 5096, which was much larger than needed for the tests.

See also comparison with `PriorityList`:

    OcularEngine INFO:  Testing STL PriorityQueue Performance...
    OcularEngine INFO:  	- 10 actions in 0ms
    OcularEngine INFO:  	- 100 actions in 1ms
    OcularEngine INFO:  	- 1000 actions in 11ms
    OcularEngine INFO:  	- 10000 actions in 109ms
    OcularEngine INFO:  	- 100000 actions in 1077ms
    OcularEngine INFO:  	- 1000000 actions in 10770ms
    OcularEngine INFO:  	- 10000000 actions in 107951ms
    OcularEngine INFO:  
    OcularEngine INFO:  Testing Ocular PriorityMultiQueue Performance...
    OcularEngine INFO:  	- 10 actions in 0ms
    OcularEngine INFO:  	- 100 actions in 0ms
    OcularEngine INFO:  	- 1000 actions in 0ms
    OcularEngine INFO:  	- 10000 actions in 6ms
    OcularEngine INFO:  	- 100000 actions in 64ms
    OcularEngine INFO:  	- 1000000 actions in 648ms
    OcularEngine INFO:  	- 10000000 actions in 6458ms
    OcularEngine INFO:  
    OcularEngine INFO:  Testing Ocular PriorityList Performance...
    OcularEngine INFO:  	- 10 actions in 0ms
    OcularEngine INFO:  	- 100 actions in 0ms
    OcularEngine INFO:  	- 1000 actions in 1ms
    OcularEngine INFO:  	- 10000 actions in 9ms
    OcularEngine INFO:  	- 100000 actions in 96ms
    OcularEngine INFO:  	- 1000000 actions in 962ms
    OcularEngine INFO:  	- 10000000 actions in 9631ms
    OcularEngine INFO:  
    OcularEngine INFO:  PriorityContainerComparisonTest complete with 0 tests failed (3 total)