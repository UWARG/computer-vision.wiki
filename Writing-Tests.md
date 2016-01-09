Testing should be done in a directory inside the submodule called test, which should be included in the submodule's CMakeLists.txt via add_subdirectory and should have its own CMakeLists.txt.



Tests can be run by subclassing either the Test class or SimpleTest class (both defined in core/test.h).
SimpleTest is a simplified partial implementation of Test meant for tests with boolean results.
For more complicated testing (such as testing accuracy of object detection) you can use the Test class, which allows for tests with arbitrary results, however you do need to define a mean and deviation (for tests that might have variable results for the same input) calculation for your test results. 

You also need to define operator<< for your test results so that the results can be recorded.

#### Example
file: modules/mymodule/test/test.cpp
```cpp
#include "test.h"
#include "foo.h" // declares type foo

class MyTest : public SimpleTest<foo &> {
public:
    MyTest(string desc): Test(desc) { }

protected:
    bool test(foo & arg) {
        bool result = false;
        // Do test here
        return result;
    }
};

int main() {
    MyTest test("Example test");
    return test.do_test(new foo(), "foo", 1000); 
    // runs test 1000 times to ensure that it runs long enough 
    //   so that time profiling to be accurate
}
```

file: modules/mymodule/test/CMakeLists.txt
```cmake
add_executable(mytest test.cpp)
target_link_libraries(mytest Core)

# Tests
add_test(
    NAME "example test"
    COMMAND mytest
)
```

