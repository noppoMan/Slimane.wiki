# Slimane Install Guide

## First Download/Install Swift

Recently Slimane works with swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a

### Ubuntu
```sh
wget https://swift.org/builds/development/ubuntu1404/swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a/swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a-ubuntu14.04.tar.gz
tar xzvf swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a-ubuntu14.04.tar.gz
echo "PATH=/your/path/to/swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a-ubuntu14.04/usr/bin:$PATH" >> ~/.bashrc

~/.bashrc
swift -v
```

### Mac OSX

* Download https://swift.org/builds/development/xcode/swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a/swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a-osx.pkg
* Double Click and install
```sh
swift -v
```

## Package.swift

```swift
import PackageDescription

let package = Package(
    name: "SlimaneApp",
    dependencies: [
        .Package(url: "https://github.com/noppoMan/Slimane.git", majorVersion: 0, minor: 7)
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

**hiredis is not required for Slimane. If you wanna build slimane-example then need to install**

```sh
# build and install libuv
git clone https://github.com/libuv/libuv.git && cd libuv
sh autogen.sh
./configure
make
make install

# build and install hiredis
git clone https://github.com/redis/hiredis && cd hiredis
make
make install
```

### Mac OS X

#### brew

```sh
brew install libuv openssl hiredis
brew link libuv --force
brew link openssl --force
brew link -f hiredis
```

## Build
```sh
# If you have the old build, need to run
# make clean

make debug
```

## Release build
```sh
make
```
## Testing
```sh
make test
```

## Try First Slimane Project

You can easy to start first Slimane app with [Slimane-Fullstack](https://github.com/noppoMan/Slimane-Fullstack)

### Getting Started
```sh
git clone https://github.com/noppoMan/Slimane-Fullstack
cd Slimane-Fullstack
make debug
```

### Launch app
```sh
# Launch Single Thread app
.build/debug/Example

# Launch Cluster app
.build/debug/Example --cluster
```

## Trouble Shooting

### LD_LIBRARY_PATH
If You got `error while loading shared libraries: libuv.so.1: cannot open shared object file: No such file or directory`,
Add /usr/local/lib into LD_LIBRARY_PATH

```sh
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```