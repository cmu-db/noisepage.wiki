### Build and Run ALL Unit Test Cases

Peloton uses [AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer) to detect memory errors including leaks. It's faster and more lightweight to execute than Valgrind, and is enabled on our automated testing infrastructure (i.e., [TravisCI](https://travis-ci.org/cmu-db/peloton/) and [Jenkins](http://jenkins.db.cs.cmu.edu:8080/blue/organizations/jenkins/peloton/activity)). If you are planning to contribute to Peloton, it is highly recommended to enable AddressSanitizer locally.

To build and run **all** tests:

```Shell
cmake -DCMAKE_BUILD_TYPE=Debug -DUSE_SANITIZER=Address ..
make -j4 check
```

If you are on macOS, you may need to disable container overflow checks due to false positives like so:

```Shell
ASAN_OPTIONS=detect_container_overflow=0 make -j4 check
```

The above commands perform parallel build and test. You can control the degree of parallelism by changing the value of the `-j` parameter with the number of cores you have.  

### Build and Run INDIVIDUAL Unit Test Case

Here's the command to build an individual test:

```Shell
make $TEST_NAME
```

`EXAMPLE:`
```Shell
make sample_test
```
To run an [individual test](https://cmake.org/Wiki/CMake/Testing_With_CTest#Running_Individual_Tests) using `ctest`, list the test cases:

```Shell
ctest -N
```

Then run it thus:

```Shell
ctest -I 26,26 -V
```
### Write new Unit Test Cases

Refer to the README in the `test` subfolder: https://github.com/cmu-db/peloton/blob/master/test/README.md

### Valgrind Command

***ADVANCED:*** 
It is also possible to run tests using Valgrind. In order to do so, you **must** recompile Peloton and tests without address sanitization. AddressSanitizer and Valgrind are not compatible!

Here's the `valgrind` command to run an individual test (once it has already been built) :

```Shell
valgrind "--trace-children=yes" "--leak-check=full" "--track-origins=yes" "--soname-synonyms=somalloc=*jemalloc*" "--error-exitcode=1" "--suppressions=/$LOCATION_OF_PELOTON_SOURCE_DIR/third_party/valgrind/valgrind.supp /$LOCATION_OF_PELOTON_BUILD_DIR/test/$TEST_NAME
```

`EXAMPLE:`
```Shell
valgrind "--trace-children=yes" "--leak-check=full" "--track-origins=yes" "--soname-synonyms=somalloc=*jemalloc*" "--error-exitcode=1" "--suppressions=/home/parallels/git/peloton/third_party/valgrind/valgrind.supp" ./test/sample_test
```