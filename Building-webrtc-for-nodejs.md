This project uses [WebRTC](https://webrtc.org/) bindings for nodejs: https://github.com/js-platform/node-webrtc/.
These bindings mimic the [browser API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) of WebRTC.

node-webrtc creates a nodejs DLL called `wrtc.node`. This page gives some hints how our own [release of wrtc.node](https://github.com/FAForever/node-webrtc/releases) has been build. This is necessary, because the prebuild DLL was 64bit only and didn't announce TURN candidates.

Basically you compile WebRTC and use the package with a static library and its header files to compile the node-webrtc module.

## Compiling WebRTC
_Update: I compile webrtc now on Appveyor: https://github.com/FAForever/libwebrtc/blob/dev/appveyor.yml which is much easier and only takes ~40 minutes_

I decided to use a [CMake superbuild project](https://github.com/aisouard/libwebrtc) to compile WebRTC. I made some patches to [our fork](https://github.com/FAForever/libwebrtc) to fix some errors and adjust the packaging for node-webrtc. To compile it from scratch you need a lot of time and disk space. 
First install [Visual Studio 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48146) and make sure to select 
* Visual C++, which will select three sub-categories including MFC
* Universal Windows Apps Development Tools > Tools
* Universal Windows Apps Development Tools > Windows 10 SDK (some latest version)

Install [CMake](https://cmake.org/download/), [Git](https://git-scm.com/download/win) and [Ninja](https://github.com/ninja-build/ninja/releases) (just copy `ninja.exe` to PATH, e.g. to `C:\Windows`)

Then open a Visual Studio x86 native command prompt and run
```
git clone https://github.com/FAForever/libwebrtc.git
cd libwebrtc
git submodule init
git submodule update
mkdir out
cd out
cmake -G "Ninja" -DCMAKE_BUILD_TYPE=Release -DTARGET_CPU=x86 ..
ninja
ninja package
```
This should create a `libwebrtc-1.0.1-nodewrtc-win-x86.7z` file similar to [this one](https://github.com/FAForever/libwebrtc/releases) which you can now use to build node-webrtc.

## Compiling node-webrtc
First [install nodejs](https://nodejs.org/dist/v7.5.0/node-v7.5.0-x64.msi).
As [described here](https://github.com/js-platform/node-webrtc/wiki/Building) you do 
```
git clone https://github.com/js-platform/node-webrtc.git
```
Then copy the content of the libwebrtc archive to `node-webrtc/third_party/webrtc/`. Inside `node-webrtc` run
```
npm install --build-from-source
```
and you should get a `node-webrtc/build/Release/wrtc.node` file.

