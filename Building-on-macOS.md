# Building the Story of Alicia Launcher on macOS

This page covers the normal ways to build the launcher from source. The packaging scripts already contain the project specific build steps, so most contributors do not need to reproduce them by hand.

## Requirements

- Xcode Command Line Tools
- CMake
- Qt 6
- Swift from Xcode

A full launcher build also uses a 32 bit MinGW toolchain for the Alicia diagnostic hook. The expected compiler names are `i686-w64-mingw32-gcc` and `i686-w64-mingw32-g++`. 

This package can be installed by homebrew:
```sh
brew install mingw-w64
```

`spdlog` is downloaded by CMake when it is not already available.

## Get the source

```sh
git clone https://github.com/Story-Of-Alicia/soa-launcher-qt.git
cd soa-launcher-qt
```

### Development build

For normal development work, build directly with CMake and Ninja.

```sh
cmake -S . -B build-macos -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DBUILD_TESTING=ON

cmake --build build-macos --parallel
ctest --test-dir build-linux --output-on-failure
```

Run the launcher with:

```sh
./build-macos/soa_launcher
```

If the 32 bit MinGW toolchain is missing, a normal developer build can still be created without the optional Alicia diagnostic hook.

### Local app

```sh
./packaging/macos/build-local.sh
```

The script builds the launcher, runs the tests, deploys the Qt libraries, checks the application bundle, and prints the path to the finished unsigned `.app`.

The default build targets both Intel and Apple Silicon. The Qt installation must contain every architecture requested by the build. For a single architecture developer build, set `SOA_MACOS_ARCHS` to either `arm64` or `x86_64`.

Example for Apple Silicon:

```sh
SOA_MACOS_ARCHS=arm64 ./packaging/macos/build-local.sh
```


Example for Intel:
```sh
SOA_MACOS_ARCHS=x86_64 ./packaging/macos/build-local.sh
```

### Release DMG

Official macOS releases use:

```sh
./packaging/macos/build-release-macos-local.sh
```

The release script requires the project signing identity, Apple notarization credentials, and the launcher update signing key. The signing details are documented in `packaging/macos/SIGNING.md`.

## Tests

For an existing CMake build directory, run:

```sh
ctest --test-dir build-macos --output-on-failure
```

On macOS, `build-local.sh` already runs the tests as part of the build.
