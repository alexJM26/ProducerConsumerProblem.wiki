# Project Goal



# Project Overview

The project consists of three files.

## sharedMemory.hpp
This file defines the shared memory used by both the producer and consumer processes and some global variables. The memory is implemented as a structure containing the table for the produced/consumed items and all semaphores. 

The global variables contain ```table_size```, which defines the number of spaces in the shared memory table, and ```size```, which limits the amount of items produced/consumed by the producer and consumer processes.

# Project Accomplishments