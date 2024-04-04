# Project Goal



# Project Overview

The project consists of three files.

## sharedMemory.hpp
This file defines the shared memory used by both the producer and consumer processes and some global variables. 

The global variables contain ```table_size``` (defines the number of spaces in the shared memory table) and ```size``` (limits the number of items produced/consumed by the producer and consumer processes).

The shared memory is implemented as a structure ```sharedMemory``` that contains a circular array and three semaphores.

# Project Accomplishments