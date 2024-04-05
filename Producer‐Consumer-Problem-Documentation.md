# Project Goal

The goal of the project was to fulfill the requirements given by the following assignment:

> The producer generates items and puts items onto the table. The consumer will pick up items. The table can only hold two items at the same time. When the table is complete, the producer will wait. When there are no items, the consumer will wait. We use semaphores to synchronize producer and consumer.  Mutual exclusion should be considered. We use threads in the producer program and consumer program. Shared memory is used for the “table”.

This was to be done in either C or C++ and to be executable on a Linux machine. 

# Project Overview

The project consists of three files.

## sharedMemory.hpp
This file defines the shared memory used by both the producer and consumer processes and some global variables. Additionally, all headers used in this project can be found at the top of this file.

The global variables contain ```table_size``` (defines the number of spaces in the shared memory table) and ```size``` (limits the number of items produced/consumed by the producer and consumer processes).

The shared memory is implemented as a structure ```sharedMemory``` that contains a circular array and three semaphores.<br>
- ```in``` indicates the index of the table that the next produced item will be placed into. ```out``` indicates the index of the table that the next consumed item will be taken from. These variables are used to treat the ```table``` array as a circular array.<br>
- ```sem_t available``` is the semaphore that controls when processes/threads can enter their critical sections.<br>
- ```sem_t elementsOpen``` is the semaphore that keeps track of how many spaces within the table are empty. When it becomes 0, it means the table is full. Therefore, it is responsible for making the producer wait when the table is full.
- ```sem_t elementsUsed``` is the semaphore that keeps track of how many spaces within the table are being used. When it becomes 0, it means the table is empty. Therefore, it is responsible for making the consumer wait when the table is empty. 

## producer.cpp

This file has two main sections. 

```int main()``` opens the shared memory for use, initializes the semaphores, initializes in and out, and sets a random seed for the randomly produced items. After this, it creates two producer threads (```t1``` and ```t2```) to run at once before joining them and ending the program. 

The ```void producer(sharedMemory* ptr)``` function actually produces the items and therefore contains the critical section of the producer process. Each loop involves the following:
1. Wait if the table is full (by checking the ```elementsOpen``` semaphore), and then wait again if another process or thread is in its critical section (by checking the ```available``` semaphore).
2. Randomly produce an item, add it into the element with index ```in```, and then increment ```in``` appropriately. 
3. Signal (increment) the ```elementsUsed``` semaphore and the ```available``` semaphore.

There is also a ```sleep(1)``` within the loop to demonstrate the process of the producer-consumer problem at a more observable pace.  

## consumer.cpp 

This file has two main sections. 

```int main()``` opens the shared memory for use and creates two consumer threads (```t1``` and ```t2```) to run at once before joining them and ending the program. At the very end, the consumer process unlinks from the shared memory object. 

The ```void consumer(sharedMemory* ptr)``` function actually consumes the items and therefore contains the critical section of the process. Each loop involves the following:
1. Wait if the table is empty (by checking the ```elementsUsed``` semaphore), and then wait again if another process or thread is in its critical section (by checking the ```available``` semaphore).
2. Consume the item at index ```out``` and then increment ```out``` appropriately. 
3. Signal (increment) the ```elementsOpen``` semaphore and the ```available``` semaphore.

There is also a ```sleep(1)``` within the loop to demonstrate the process of the producer-consumer problem at a more observable pace.  

# Project Accomplishments

I chose to implement the project using C++ rather than C due to my greater familiarity with the former. 

I had a good understanding of the theory behind the producer-consumer problem, semaphores, shared memory, and threads prior to completing this project, but I lacked the knowledge of how to implement these ideas. Completing this assignment strengthened my knowledge of these concepts and made me familiar with the tools I could use to implement them. I now know how to utilize various C++ and C headers to create shared memory between processes, create and utilize semaphores, and create threads. 