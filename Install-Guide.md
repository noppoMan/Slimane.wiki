# Slimane Install Guide

## Package.swift

```swift
import PackageDescription

let package = Package(
    name: "SlimaneApp",
    dependencies: [
        .Package(url: "https://github.com/noppoMan/Slimane.git", majorVersion: 0, minor: 2)
    ]
)
```

## Install Guide

### Ubuntu

#### Install build tools for native libraries

#### apt-get
```sh
# Install build tools and libssl-dev
sudo apt-get upgrade
sudo apt-get install build-essential libtool libssl-dev
sudo apt-get install automake clang
```

#### Build and Install native libraries

```sh
# build and install libuv
git clone https://github.com/libuv/libuv.git && cd libuv
sh autogen.sh
./configure
make
make install
```

### Mac OS X

#### brew

```sh
brew install libuv openssl
brew link libuv --force
brew link openssl --force
```

## Build
```sh
make
```

## Testing
```sh
make debug
make test
```

### LD_LIBRARY_PATH
If You got `error while loading shared libraries: libuv.so.1: cannot open shared object file: No such file or directory`,
Add /usr/local/lib into LD_LIBRARY_PATH

```sh
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```
