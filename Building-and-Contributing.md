The build for SidebandOS is fairly complex, but if you think you have some time to contribute, consider this:
* Builds are done on MacOS, you'll need something recent, probably Sonoma or newer.  An M-chip mac is not required so far.
* Interest in Kivy, Swift, Python, PythonSwiftLink (PSL), Sideband...  or all of them.
* Interest in learning about Reticulum & RNodes

If that's you, here are some initial steps to try:
1. Setup a build environment for PSL / Kivy
1. Run a Kivy HelloWorld on Mac/iPhone/iPad

### 1 Getting Started - build environment

You should install Python 3.11 and brew on Mac.  The Python project has installable binaries and they work well.  The python shipped with MacOS does not normally work for Kivy out-of-the-box.

The SidebandOS build uses PythonSwiftLink, a newer library system that incorporates Kivy (which Sideband is built on), while also allowing direct access to Swift on iOS.  Look here for information on installing PSL:
> https://pythonswiftlink.github.io/Wiki/setup/

> https://pythonswiftlink.github.io/Wiki/project/kivy/create/

### 2 (TODO) Kivy HelloWorld
