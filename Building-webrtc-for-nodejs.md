This project uses [WebRTC](https://webrtc.org/) bindings for nodejs: https://github.com/js-platform/node-webrtc/
These bindings mimic the [browser API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API) of WebRTC.

node-webrtc creates a nodejs DLL called `wrtc.node`. This page gives some hint how our own [release of wrtc.node](https://github.com/FAForever/node-webrtc/releases) has been build. Basically you compile WebRTC and use the package with a static library and its header files to compile the node-webrtc module.

## Compiling WebRTC
I decided to use a [CMake superbuild project](https://github.com/aisouard/libwebrtc) to compile WebRTC. I made some patches to [our fork](https://github.com/FAForever/libwebrtc) to fix some errors and adjust the packaging for node-webrtc. To compile it from scratch you need a lot of time and disk space. Install [Visual Studio 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48146) and make sure to select 
* Visual C++, which will select three sub-categories including MFC
* Universal Windows Apps Development Tools > Tools
* Universal Windows Apps Development Tools > Windows 10 SDK (some latest version)

Install (CMake)[https://cmake.org/download/] and (Ninja)[https://github.com/ninja-build/ninja/releases] (just copy `ninja.exe` to PATH, e.g. to `C:\Windows`)