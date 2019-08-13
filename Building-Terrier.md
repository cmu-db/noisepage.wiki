The following instructions are for building Terrier from the command line. If you'd like to use an IDE (recommended for development), please see our [CLion instructions](https://github.com/cmu-db/terrier/wiki/Develop-and-Debug-with-CLion).

If you are a developer, please see our [[Development Builds]] page. For debuggers to provide useful diagnostic information, a `Debug` build is required.  

For a build that has maximum performance, create a `Release` build by executing the following in the root of the Terrier project:

    mkdir release
    cd release
    cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_WARNING_LEVEL=Production ..
    make -j4

You will find a `terrier` binary under the `release` folder.

If CMake is unable to locate LLVM on macOS, set the `LLVM_DIR` environment variable:

    LLVM_DIR=/usr/local/Cellar/llvm/8.0.1

The [EnvPane](https://github.com/hschmidt/EnvPane) utility is useful for managing global environment variables on macOS.