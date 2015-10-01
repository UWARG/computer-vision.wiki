## Adding a New Class
The project is divided into modules. Any class that is specific to a certain module should be stored in that module's directory. Classes that need to be accessed by multiple modules should go in Core.

The class should be declared in a header file of the same name as the class and placed in the appropriate module's include directory.

For example: Suppose we are creating class Foo in module Core

File: modules/core/include/foo.h
```c++
#ifndef FOO_H_INCLUDED
#define FOO_H_INCLUDED

/**
 * @class Foo
 *
 * Foo description goes here
 *
 * @brief optional briefer description goes here
 */

#include "bar.h"

class Foo : public Bar {
    public:

        /**
         * Constructor for foo
         * 
         * @param baz description of param baz immediately follows variable name
         */
        Foo(int baz);

        /**
         * Getter for baz
         * 
         * @returns description of value returned
         */
        int get_baz();

    private:
        /**
         * Description of baz
         */
         int baz;

};

#endif // FOO_H_INCLUDED
```

The corresponding source file which contains the definitions for the class Foo is placed in the src folder

File: modules/core/src/foo.cpp
```c++

#include "foo.h"

Foo::Foo(int baz) : baz(baz) { }

int Foo::get_baz() {
    // note that while documentation is not needed in source files 
    //     comments are greatly appreciated
    return baz;
}
```

However we're not done yet. While header files when placed in the proper directory are immediately ready for use, source files must be added to the module's CMakeLists.txt file to be compiled into the module.

File: modules/core/CMakeLists.txt

```cmake
include_directories(include)
add_library(Core src/foo.cpp src/frame.cpp src/pixel_target.cpp src/target.cpp)
```
Your source file should be added to the arguments of the add_library function (ideally in retaining alphabetical order for readability)

#### But what if bar is part of an external library?
If you've forgotten what bar is already notice that it is an external class included in foo.h

The first question to answer is whether or not the use of baz can be avoided. In particular it may provide functionality that is already available in one of the project's current dependencies. Unless it provides substantially improved functionality over what is already available it probably shouldn't be added to the project.

If you determine that baz is a necessary dependency, then it needs to be added to CMakeLists.txt as well. As long as it is only being used in one module, it can be defined in that module's CMakeLists.txt rather than the global CMakeLists.txt.

For simplicity we will assume bar.h is part of the package Bar

File: modules/core/CMakeLists.txt
```cmake
include_directories(include)
find_package(Bar)
if(Bar_FOUND)
    include_directories(${Bar_INCLUDE_DIRS})
    add_library(Core ${Bar_LIBRARIES} src/foo.cpp src/frame.cpp src/pixel_target.cpp src/target.cpp)
endif()
```

And we're done.
Now if you re-run cmake and re-build Foo should be built into the project.

## Adding Tests
TODO: