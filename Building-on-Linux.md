This page covers the normal ways to build the launcher on Linux from source. The packaging scripts already contain the project specific build steps, so most contributors do not need to reproduce them by hand.

## Requirements

- C++20 compiler
- CMake 3.21.1 or newer
- Ninja 
- Qt 6 
- Swift
- OpenSSL 3

A full launcher build also uses a 32 bit MinGW toolchain for the Alicia diagnostic hook. The expected compiler names are `i686-w64-mingw32-gcc` and `i686-w64-mingw32-g++`. The name of this package changes depending on distro.

`spdlog` is downloaded by CMake when it is not already available.

## Get the source

```sh
git clone https://github.com/Story-Of-Alicia/soa-launcher-qt.git
cd soa-launcher-qt
```

### Development build

For normal development work, build directly with CMake and Ninja.

```sh
cmake -S . -B build-linux -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DBUILD_TESTING=ON

cmake --build build-linux --parallel
ctest --test-dir build-linux --output-on-failure
```

Run the launcher with:

```sh
./build-linux/soa_launcher
```

If the 32 bit MinGW toolchain is missing, a normal developer build can still be created without the optional Alicia diagnostic hook.

### Local AppImage

Use the local packaging script when you want an AppImage for testing.

```sh
./packaging/linux/build-local.sh
```

The script creates:

```text
packaging/linux/Story_Of_Alicia-x86_64.AppImage
```

This is a local build. It does not create signed launcher update metadata and it does not enforce the release portability policy.

### Release AppImage

Maintainers use:

```sh
SOA_UPDATE_SIGNING_KEY=/path/to/soa-update-key.pem \
  ./packaging/linux/build-release-linux-local.sh
```

The release script runs the project tests, performs the Linux portability checks, creates the versioned AppImage, and generates signed update metadata.

## Tests

For an existing CMake build directory, run:

```sh
ctest --test-dir build-linux --output-on-failure
```
