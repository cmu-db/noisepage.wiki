## Supported Platforms
* Ubuntu 18.04 (LTS)
* macOS 10.13+

If you are not running natively on one of the above supported platforms:

1. If you wish to do development on Terrier, the recommended approach is to use a VM running one of the supported OSes.
1. If you merely wish to run Terrier, Docker may be used instead of a VM.

## Toolchain
* C++17-enabled compiler (GCC 7.0+ or Apple Clang 9.1+)
* CMake 3.2+
* LLVM 6.0+

## Ubuntu Setup

1. Install git:

    ```sh
    sudo apt install git
    ```

2. Clone the Terrier repository:

    ```sh
    git clone --recursive https://github.com/cmu-db/terrier.git
    ```

3. Install the [package dependencies](https://github.com/cmu-db/terrier/blob/master/script/installation/packages.sh):

    ```sh
    cd terrier/script/installation
    sudo bash packages.sh
    ```

4. Proceed to [[Building Terrier]].

## macOS Setup

1. Command Line Tools: Download Command Line Tools for your system from [Apple](https://developer.apple.com/download/more/?q=command%20line) (login required). The latest confirmed working version is Command Line Tools for Xcode 9.4.

2. Clone the Terrier repository:

    ```sh
    git clone --recursive https://github.com/cmu-db/terrier.git
    ```

3. Install the [package dependencies](https://github.com/cmu-db/terrier/blob/master/script/installation/packages.sh):

    ```sh
    cd terrier/script/installation
    bash packages.sh
    ```
    If you encounter permissions issues, run `brew doctor` and follow the instructions.

4. Proceed to [[Building Terrier]].