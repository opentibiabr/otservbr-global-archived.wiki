OTServBR-Global requires at least gcc 5.0, which is available in Debian 9.

## 1. Install the required software
The following command will install Git, CMake, a compiler and the libraries used by OTServBR-Global. 

Git will be used to download the source code, and CMake will be used to generate the build files.

```
sudo apt-get install git cmake build-essential ca-certificates libcurl4-openssl-dev libjsoncpp-dev libboost-date-time-dev libboost-system-dev libboost-filesystem-dev libboost-iostreams-dev libcrypto++-dev libgmp-dev liblua5.2-dev libluajit-5.1-dev libmariadb-dev-compat libpugixml-dev zlib1g-dev
```
Replace `libmariadb-dev-compat` with `libmysqlclient-dev` on Debian 8 and below.

Install spdlog (do not use the apt-get install spdlog as it is in an very old version)

```
git clone --depth 1 --branch v1.8.2 https://github.com/gabime/spdlog.git
cd spdlog && mkdir build && cd build
cmake .. && make -j && sudo make install
```



## 2. Download the source code
```
git clone --depth 1 https://github.com/opentibiabr/otservbr-global.git
cd otservbr-global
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

Tutorial based on [Compiling on Debian GNU Linux @ forgottenserver](https://github.com/otland/forgottenserver/wiki/Compiling-on-Debian-GNU-Linux)