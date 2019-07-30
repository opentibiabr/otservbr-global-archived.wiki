> Note: since 2019-07-30 the `theforgottenserver.sln` MSVS project file is no longer configured for use with TFS SDK. Please follow [[Compiling on Windows (with vcpkg)|Compiling-on-Windows-(vcpkg)]] instead. The following tutorial applies to all versions until and including TFS SDK and master branch until commit c42d917.

***

## 1. Download the required software
To compile OTServBR-Global on Windows, you will need:
- [Visual Studio 2017 Community](https://www.visualstudio.com/) (compiler)
- [TFS SDK v3.2](https://static.otland.net/dl/tfs-sdk-3.2.zip) (dependencies)
- Boost C++ libraries for MSVC 14.1 [(32bits)](https://sourceforge.net/projects/boost/files/boost-binaries/1.66.0/boost_1_66_0-msvc-14.1-32.exe/download) [(64bits)](https://sourceforge.net/projects/boost/files/boost-binaries/1.66.0/boost_1_66_0-msvc-14.1-64.exe/download)


## 2. Install the required software
Once you have downloaded the software listed in the step above, begin by installing Visual Studio and Boost C++ libraries. Extract TFS SDK anywhere on your computer and run the file "register_tfssdk_env.bat" to set the PATH environment variable for TFS SDK, so that the compiler can find the libraries once we get to compiling the source code. Move the file "register_boost_env.bat" from TFS SDK to the directory where you installed Boost C++ libraries and run it there (it should be in the directory called boost_1_62_0).

## 3. Download the source code
If you have a Git client installed, you can clone the latest copy with this command:
```
git clone --depth 0 https://github.com/opentibiabr/OTServBR-Global.git
cd OTServBR-Global
```

If you don't have a Git client installed, you can download the latest copy of The Forgotten Server from this URL: [stable source](https://github.com/opentibiabr/OTServBR-Global/archive/master.zip) or [nightly source](stable source](https://github.com/opentibiabr/OTServBR-Global/archive/develop.zip)

## 4. Build
Find the directory vc14 in the copy of OTServBR-Global that you downloaded, and open theforgottenserver.sln. This should launch Visual Studio, and you should be good to go.

To configure the build, navigate to Build -> Configuration Manager in the menu. A dialog should pop up where you can choose between Release or Debug build, and 32-bit (Win32) or 64-bit (x64) build.

To start compiling, open the Build menu again and click on Build Solution.

---
Tutorial based on [Compiling on Windows @ forgottenserver](https://github.com/otland/forgottenserver/wiki/Compiling-on-Windows)