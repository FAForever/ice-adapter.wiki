You can build the ice-adapter using GN as part of webrtc. This has some advantages:
* Easier IDE integration when following calls into webrtc sources
* faster build times
* No CMake involved-> easier build system
* easier to debug and modify webrtc

The following steps are needed:
* Follow [this guide](https://webrtc.org/native-code/development/) to get your working copy of webrtc, but you dont need to compile it yet
* checkout [my ice-adapter branch `build_as_webrtc`](https://github.com/muellni/ice-adapter/tree/build_as_webrtc) into `src/faf-ice-adapter`
* add `deps += [ "faf-ice-adapter" ]` in `src/BUILD.gn`. I put it into line 34.

you should now be able to run `ninja faf-ice-adapter` inside `src/out/Default` to build the ice-adapter.