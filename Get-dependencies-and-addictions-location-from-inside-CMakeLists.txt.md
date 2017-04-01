Generally it's preferable to set variables like CMAKE_LIBRARY_PATH from the commandline,
but sometimes that may not be possible.

Here is a simple way to retrieve the paths for `dependencies` and `addictions`. 

> With mulle-bootstrap 3.0, those locations can vary, depending on the setup:
 
```cmake
project( foo)

cmake_minimum_required( VERSION 3.7)

execute_process( COMMAND mulle-bootstrap paths -m dependencies
                 WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
                 OUTPUT_VARIABLE DEPENDENCIES_DIR)
execute_process( COMMAND mulle-bootstrap paths -m addictions
                 WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
                 OUTPUT_VARIABLE ADDICTIONS_DIR)

message( STATUS "DEPENDENCIES_DIR is ${DEPENDENCIES_DIR}")
message( STATUS "ADDICTIONS_DIR is ${ADDICTIONS_DIR}")
```