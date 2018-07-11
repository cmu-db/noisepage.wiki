## Supported Platforms
* Ubuntu 18.04 (LTS)

## Prerequisites (software)
* CMake version >= 3.10
* LLVM 6.0

## Build

The following instructions are for building from the command line. If you'd like to use an IDE, please see the [CLion](https://github.com/cmu-db/terrier/wiki/Develop-and-Debug-with-CLion) pages. 

Before building, make sure that you have installed all its software dependencies by following the instructions above (TBD). 

Enter the `build` directory and run `cmake`:

* Ubuntu:

	```sh
	mkdir -p build
	cd build
	cmake -DCMAKE_BUILD_TYPE=Release ..
	```

* macOS:

	```sh
	mkdir -p build
	cd build
	export LLVM_DIR=/usr/local/Cellar/llvm/6.0.1/lib
	cmake -DCMAKE_BUILD_TYPE=Release ..
	```


	If your system can not find llvm under macOS, please try with following:

	```sh
	cmake -DCMAKE_PREFIX_PATH=`llvm-config-6.0 --prefix` -DUSE_SANITIZER=Address ..
	```