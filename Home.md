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

```C++
struct sharedMemory { ... }
```
Shared memory object containing a table for items and the semaphores shared between the producer and consumer processes.

```C++
char table[table_size]; // table to hold items
int in = 0, out = 0;
```
The table to hold items. in and out are used to implement table as a circular array of characters. out indicates the index of the item to be consumed next, and in indicates the index where the next item to be produced will be placed. 

```C++
sem_t available;
```
This semaphore is used to indicate when a process or thread is in its critical section. When available == 0, a process or thread is in its critical section and no other process or thread is able to enter its critical section. When available == 1, no process or thread is in its critical section and the next process or thread can enter its critical section. 

## producer.cpp

## consumer.cpp
