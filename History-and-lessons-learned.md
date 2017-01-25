# C/C++ implementation
The first requirement was to create a standalone static executable. With only a small runtime and high performance, C/C++ was chosen.
Implementing ICE from scratch is no option, so a library was needed and researching showed 3 main options:
* [PJNATH](http://www.pjsip.org/pjnath/docs/html/)
* [libnice](https://nice.freedesktop.org/wiki/) and
* [libre](https://github.com/creytiv/re).

PJNATH was skipped since the examples showed poor quality.
The first implementation started using libnice. Since it's glib based, the implementation was also based glib/gio. The have more OO/C++ feeling it uses glibmm/giomm.
As usual for new project, there was strong progress at first, but some occasions where it stopped working.

So I decided to create a testclient, based on Qt/C++ and a corresponding testserver for signalling. This allowed far more testing and it showed that it didn't became stable on Windows. So the final tests were trying to enable reliable mode in libnice and encapsulate packages and so on, but the situation didn't improve, so I stopped working on that around 29/12/2016.

Then [libsourcey](https://github.com/sourcey/libsourcey) whose ICE implementation is just a wrapper around webrtc. 