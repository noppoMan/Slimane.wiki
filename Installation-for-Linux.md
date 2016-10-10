## 1. Install Packages

```sh
sudo apt-get upgrade
sudo apt-get install build-essential libtool libssl-dev
sudo apt-get install automake clang
```

## 2. Download and Install Swift3

```sh
wget https://swift.org/builds/swift-3.0-release/ubuntu1404/swift-3.0-RELEASE/swift-3.0-RELEASE-ubuntu14.04.tar.gz
tar xzvf swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a-ubuntu14.04.tar.gz
echo "PATH=/your/path/to/swift-DEVELOPMENT-SNAPSHOT-2016-08-15-a-ubuntu14.04/usr/bin:$PATH" >> ~/.bashrc
```

## 3. Download and Install libuv

```sh
git clone https://github.com/libuv/libuv.git && cd libuv
sh autogen.sh
./configure
make
make install
```

--

### [=> Go to Hello World](https://github.com/noppoMan/Slimane/wiki/Hello-World)