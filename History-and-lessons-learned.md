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
Some discussion in [#ice-development](https://faforever.slack.com/messages/ice-development/) let to the idea of trying out webrtc in nodejs, so I started an implementation around 16/01/2017. The current source is [in the nodejs branch](https://github.com/FAForever/ice-adapter/commits/nodejs).
Currently I develop with the C++ testclient which starts the nodejs ice-adapter and tests peer connections. 

