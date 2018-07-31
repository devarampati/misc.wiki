* Needs **CMakelists.txt ** at the root directory with line **cmake_minimum_required(VERSION x.x.x)**
* **project(MyProject)** --> to give the project name
* **set (MY_VAR "hello")** --> _set()_ to create string variable
* **${MY_VAR}** --> to retrieve the set variable
* **include_directories( ${MY_SOURCE_DIR}/include)** --> to set the path for include files
* **set(CMAKE_CXX_STANDARD 11)** --> enable C++11 standard
* **set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++1y -Wall")** --> to set additional CXX flags
* **add_executable (my_executable my_source1.cpp my_source2.cpp)** --> to create a executable file
* **add_library (my_library STATIC|SHARED|MODULE my_source.cpp)** --> MODULE (not to link but load dynamically at runtime)
* **find_package (my_library COMPONENTS REQUIRED component1 component2  OPTIONAL_COMPONENTS opt_component)** --> to find the package and its components
* **target_link_libraries (my_target my_library another_library)** --> final step to link the executable with other libs

* **add_subdirectory(sub_dir_name)** -> to build in hierarchical manner. each **sub_dir** should contain its own **CMakelists.txt**
* **CMAKE_CXX_COMPILER** -> to give cxx compiler path
* **find_library( LIB_PATH libname search-path)** to link the existing library from a specific path and add it in **target_link_libraries**