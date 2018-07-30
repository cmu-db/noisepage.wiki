The following instructions are for building Terrier from the command line. If you'd like to use an IDE, please see our [CLion instructions](https://github.com/cmu-db/terrier/wiki/Develop-and-Debug-with-CLion).

If you are a developer, please see our [Developer Build](https://github.com/cmu-db/terrier/wiki/Developer-Build) page.

For a basic release build, execute the following in the root of the Terrier project:

    mkdir release
    cd release
    cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_WARNING_LEVEL=Production ..
    make -j4

If CMake is unable to locate LLVM on macOS, set the `LLVM_DIR` environment variable:

	export LLVM_DIR=/usr/local/Cellar/llvm@6.0/6.0.1/lib/llvm-6.0