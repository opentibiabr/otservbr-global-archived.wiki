## 1. Install the required software
The following command will install Git, CMake, a compiler and the libraries used by The Forgotten Server. Git will be used to download the source code, and CMake will be used to generate the build files.

```
apt-get install git cmake build-essential libboost-dev libboost-system-dev libboost-filesystem-dev libboost-iostreams-dev libcrypto++-dev liblua5.2-dev libluajit-5.1-dev libmysqlclient-dev libpugixml-dev libgmp3-dev libspdlog-dev
```

## 2. Download the source code
```
git clone --depth 1 https://github.com/opentibiabr/OTServBR-Global.git
cd OTServBR-Global
```

## 3. Checkout nightly branch (optional)
```
git checkout develop
```

## 4. Generate the build files
```
mkdir build && cd build
cmake ..
```

## 5. Build
```
make -j`nproc`
```

---

Tutorial based on [Compiling on Ubuntu @ forgottenserver](https://github.com/otland/forgottenserver/wiki/Compiling-on-Ubuntu)