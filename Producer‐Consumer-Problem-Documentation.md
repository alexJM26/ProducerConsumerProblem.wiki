# Project Goal



# Project Overview

The project consists of three files.

## sharedMemory.hpp
This file defines the shared memory used by both the producer and consumer processes and some global variables. 

The global variables contain ```table_size``` (defines the number of spaces in the shared memory table) and ```size``` (limits the number of items produced/consumed by the producer and consumer processes).

The shared memory is implemented as a structure ```sharedMemory``` that contains a circular array and three semaphores.<br>
- ```in``` indicates the index of the table that the next produced item will be placed into. ```out``` indicates the index of the table that the next consumed item will be taken from. Their values, along with the values within the table, are controlled by the producer and consumer processes.<br>
- ```sem_t available``` is the semaphore that controls when processes/threads can enter their critical sections.<br>
- ```sem_t elementsOpen``` is the semaphore that keeps track of how many spaces within the table are empty. When it becomes 0, it means the table is full. Therefore, it is responsible for making the producer wait when the table is full.
- ```sem_t elementsUsed``` is the semaphore that keeps track of how many spaces within the table are being used. When it becomes 0, it means the table is empty. Therefore, it is responsible for making the consumer wait when the table is empty.  

# Project Accomplishments