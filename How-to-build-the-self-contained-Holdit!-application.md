Holdit can be used as a command-line application or a full self-contained application.  For the latter, we use [PyInstaller](http://www.pyinstaller.org) to create the application on Windows and macOS.

Building on a Mac
-----------------

The _Holdit!_ source code directory contains a simple Makefile to run the process. To create the application, after making sure that the necessary dependencies are available on your system (including PyInstaller version 3.4 or later, as well as [inliner](https://github.com/remy/inliner) and [pandoc](https://pandoc.org)), simply run `make` at the top level of the repository:

```csh
make
```

