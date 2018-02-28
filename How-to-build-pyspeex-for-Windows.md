Download both (http://www.speex.org/downloads):
* Speex Codec Source Code
* Speex DSP Source Code

Build the libraries according to the python versions:

> Python 3.5 and later: Visual C++ Build Tools 2015 or Visual Studio 2015

> Python 3.3 and 3.4:	Windows SDK for Windows 7 and .NET 4.0
> (Alternatively, Visual Studio 2010 if you have access to it)

> Python 2.6 to 3.2:	Microsoft Visual C++ Compiler for Python 2.7
> (Alternatively, Visual Studio 2008 if you have access to it)

* Take the speex directory from `include\` and drop it into `C:\Python27\include\` (from both libraries, all headers should  reside inside the speex directory, at the end you should have `C:\Python27\include\speex\speex_types.h`)
* Drop both `.lib` files  into `C:\Python27\libs\` and call them `speex.lib` and `speexdsp.lib`

Hit `pip install <path-to-pyspeex.tar.gz>` from the MSVC directory (should contain vsvarsall.bat)