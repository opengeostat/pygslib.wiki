# Compiling pygslib in windows

This page explains how to prepare prerequisites to compile `pygslib` for Python2.7 and Python3.6 in Windows. This is valid only for Python distribution compiled with MSC 64 bits, which are the one distributed in the [official python website](https://www.python.org/) and other popular distributions such as [Anaconda](https://www.anaconda.com/download/).

> Compiling pygslib in OX and Linux is an easy task. All GNU compilers are installed by default and are fully compatible with most python distributions.

## Update setuptools
You may update setuptools before traying to compile pygslib. Try this `pip install --upgrade setuptools` or `conda update setuptools` if you are a `conda` user.

## Installing MSVC compiler
Any Python package with compiled code may match the Python interpreter used. Most python interpreters for windows are compiled with microsoft visual studio C compiler. You will  need the right Microsoft VC runtime libraries installed, however, the compilation of your modules can be with alternative compilers such as GNU gcc and gfortran.

Check requirements in [the oficial python wiki][baf5aab0]. You may want to install the compact version Visual C++ 9.0 to compile pygslib for Python 2.7 and Visual C++ 14.0 to compile pygslib for Python 3.6.

## Installing MSVC compiler for Python 3.6
Install the community version of [Microsoft Build Tools for Visual Studio 2017](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017).

## Installing MSVC compiler for Python 2.7
Install the Microsoft Visual C++ 9.0 standalone: Visual C++ Compiler for Python 2.7 (x86, x64). This may be found in [here](https://www.microsoft.com/download/details.aspx?id=44266)

## Install the Mingw-w64 compiler
You will require this to compile the code in Fortran and optionally the code cython with `gfortran` and `gcc`.  

> Do not install mingw with conda! Note that conda comes with a mingw package but we had problems to make it work with Python 3.6 and sometimes with Python 2.7.

Go to the [Mingw-w64 oficial page][caf5aab0], download and install Mingw-64. Make sure to select the distribution compatible with Python 3.6 and 2.7 distributions during installation, for example, `x86_64-7.3.0-posix-seh-rt_v5-rev0`

Make sure the path to `mingw64\bin\` is in the windows system environment variable `PATH`. There are two ways of testing this:
- going to the path and make sure the line `C:\Program Files\mingw-w64\x86_64-7.3.0-posix-seh-rt_v5-rev0\mingw64\bin\` is there, and
- call `gfortran` and `gcc` and make sure they are recognized by the system. For example, the block of code below shows that `gfortran` was recognized by the system and executed.  

```
c:>gfortran
gfortran: fatal error: no input files
compilation terminated.
```

  [baf5aab0]: https://wiki.python.org/moin/WindowsCompilers "WindowsCompilers"
  [caf5aab0]: http://mingw-w64.org/doku.php "Mingw for 64 bits"

## Other general prerequisites
You probably may need to install `libpython v1 or v2.1`, `vc=9`, and `vs2008_runtime` to compile `pygslib` for Python 2.7. These are easy to install with `conda install libpython vc vs2008_runtime`

For Python 3.6 you may need only `vc=14`.

## Pygslib dependencies
To build and run `pygslib` make sure you have all the dependencies required, for example:
  - numpy
  - pandas >=0.17
  - matplotlib
  - scipy
  - vc ==9
  - vs2008_runtime
  - colour
  - pyevtk
  - ipython
  - vtk  >=6.0
  - ipython
  - bokeh

## Useful notes
You can force setuptools to use an specific compiler, for example:

`python setup.py config --compiler=mingw32 build --compiler=mingw32 install`

Note that the string `mingw32` is generic, setuptools will use the 64 bit version.  

`pygslib` was successfully compiled with mingw-w64 for Python 2.7 and 3.6 in Windows.

The compiler for Python 3.6, for some obscure reason, do not copy the build content (compiled \*.dll files with your Python modules) into the root directory of pygslib. If you use `python setup.py develop` the system will not find the Python modules. For this reason, at the end of `setup.py` you will find this line of code:

```Python
# copy dll if so is windows
  if os.name=='nt' and sys.version_info[0]==3:
      os.system('copy build\\lib.win-amd64-3.6\\pygslib\\.libs\\*.dll pygslib\\gslib\\')
```

This is handy if you are working in development mode and do not want to install the package each time you make a change.  
