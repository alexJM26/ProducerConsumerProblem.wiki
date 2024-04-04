# Producer-Consumer Problem Wiki

## Execution Example

The following is an example of the execution of the producer and consumer programs.

```bash
[user@hornet Project1]$ ./producer & ./consumer &
[1] 2735532
[2] 2735533
Produced Item: a
Consumed item: a
Produced Item: c
Consumed item: c
Produced Item: d
Consumed item: d
Produced Item: b
Consumed item: b
[1]-  Done                    ./producer
[2]+  Done                    ./consumer
[user@hornet Project1]$
```

## sharedMemory.hpp

Shared memory object containing a table for items and the semaphores shared between the producer and consumer processes.
```C++
struct sharedMemory { ... }
```

## producer.cpp

## consumer.cpp
