#### 1. Download/install the required software

To compile on Windows, you will need to download and install:
* [Git](https://git-scm.com/download/win)
* [Visual Studio 2019 Community](https://www.visualstudio.com/vs/) (compiler)
* [vcpkg](https://github.com/Microsoft/vcpkg) (package manager)

#### 2. Set up vcpkg

Make sure to follow full installation of `vcpkg`, per [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start) execute the following in _cmd_ or _Powershell_:

To open Powershell navigate to your desired directory and choose `Open PowerShell window here` (shift + right click).

If you prefer `cmd` (command prompt) click on your `Start` windows button or just use the windows key on your keyboard and search for `cmd` then navigate to your desired directory using `cd` e.g. you want to have your vcpkg folder on root of your C drive:
```
cd C:\
```
Then you can safely proceed with configuring vcpkg:

```
git clone https://github.com/Microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
```

#### 3. Download the source code

    git clone --recursive https://github.com/opentibiabr/otservbr-global.git

#### 4. Install libraries

Choose one set of libraries, depending on the target platform and execute the following in _cmd_ or _Powershell_:

* For 64-bit (x64) build:

      .\vcpkg install --triplet x64-windows boost-asio boost-filesystem boost-iostreams boost-lockfree boost-system boost-variant cryptopp curl jsoncpp libmariadb luajit mpir pugixml zlib

* For 32-bit (Win32) build:

      .\vcpkg install boost-asio boost-filesystem boost-iostreams boost-lockfree boost-system boost-variant cryptopp curl jsoncpp libmariadb luajit mpir pugixml zlib

* Make libraries available to Visual Studio: 

      .\vcpkg integrate install

#### 5. Build

1. **Open `vc14/otservbr-global.vcxproj`**. This should launch Visual Studio.

1. Choose build configuration from the drop downs (Debug or Release and Win32 or x64). For best performance choose Release & x64.

1. To start compiling **press F7**.

---

Tutorial based on [Compiling on Windows (vcpkg) @ forgottenserver](https://github.com/otland/forgottenserver/wiki/Compiling-on-Windows-%28vcpkg%29)