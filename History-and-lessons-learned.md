# C/C++ implementation
Development started around 19/09/2016. The first requirement was to create a standalone static executable. With only a small runtime and high performance, C/C++ was chosen.
Implementing ICE from scratch is no option, so a library was needed and researching showed 3 main options:
* [PJNATH](http://www.pjsip.org/pjnath/docs/html/)
* [libnice](https://nice.freedesktop.org/wiki/) and
* [libre](https://github.com/creytiv/re).

PJNATH was skipped since the examples showed poor quality.

## libnice/glib/glimm implementation
The first implementation started using libnice. 
Since it's glib based, the implementation was also based glib/gio. The have more OO/C++ feeling it uses glibmm/giomm.
As usual for new project, there was strong progress at first, but some occasions where it stopped working.

Around 06/12/2016 I decided to create a testclient, based on Qt/C++ and a corresponding testserver for signalling. This allowed far more testing and it showed that it didn't became stable on Windows. So the final tests were trying to enable reliable mode in libnice and encapsulate packages and so on, but the situation didn't improve, so I stopped working on that around 29/12/2016.

## Trying libsourcey/webrtc
Then [libsourcey](https://github.com/sourcey/libsourcey) whose ICE implementation is just a wrapper around webrtc. A lot of effort was spent on [building webrtc](https://github.com/muellni/webrtc), but the libsourcey test program had some runtime error at the end, trying to create an audio device. This was around 10/01/2017.

# Nodejs implementation
Some discussion in [#ice-development](https://faforever.slack.com/messages/ice-development/) let to the idea of trying out webrtc in nodejs, so I started an implementation around 16/01/2017. 
This implementation turned out to work much better than the libnice based one.

Currently it looks like the ice-adapter will be released based on nodejs.

# Go implementation
For the record: There's also a [go binding](https://github.com/keroserene/go-webrtc) of webrtc. 
My initial test with getting the chat demo to run was working well.

Go has the benefit of having much easier built-in distribution methods. I was able to produce an exectuable of the chat demo with 12 MB in size and only a few commands:
```
> sudo pacman -S go #install go for your OS
> mkdir -p $HOME/go/src/github.com/keroserene
> cd $HOME/go/src/github.com/keroserene
> git clone https://github.com/keroserene/go-webrtc
> cd go-webrtc #this folder somehow needs to be located at $HOME/go/src/github.com/keroserene/go-webrtc
> go install
> go build ./demo/chat/chat.go
> strip -s ./chat
> ls -sh ./chat
12M ./chat
> ldd ./chat #these are basically the libs webrtc links dynamically
linux-vdso.so.1 (0x00007ffd629a0000)
libdl.so.2 => /usr/lib/libdl.so.2 (0x00007ff074476000)
libX11.so.6 => /usr/lib/libX11.so.6 (0x00007ff074137000)
librt.so.1 => /usr/lib/librt.so.1 (0x00007ff073f2f000)
libpthread.so.0 => /usr/lib/libpthread.so.0 (0x00007ff073d11000)
libstdc++.so.6 => /usr/lib/libstdc++.so.6 (0x00007ff073989000)
libm.so.6 => /usr/lib/libm.so.6 (0x00007ff073676000)
libgcc_s.so.1 => /usr/lib/libgcc_s.so.1 (0x00007ff07345f000)
libc.so.6 => /usr/lib/libc.so.6 (0x00007ff0730bb000)
/lib64/ld-linux-x86-64.so.2 (0x00007ff07467a000)
libxcb.so.1 => /usr/lib/libxcb.so.1 (0x00007ff072e92000)
libXau.so.6 => /usr/lib/libXau.so.6 (0x00007ff072c8e000)
libXdmcp.so.6 => /usr/lib/libXdmcp.so.6 (0x00007ff072a88000)

```

