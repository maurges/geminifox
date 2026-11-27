# Geminifox

A gemini browser that works from inside of firefox. You can use your usual tab
manager, bookmarks, and all in the familiar interface.

## Installation

Firefox doesn't allow web extensions to open TCP connections, so you will have
to install a native connector as well as a browser addon.

You can get the native binary from the releases page:

=> https://github.com/maurges/geminifox/releases

Download the version for your platform, it's statically linked and doesn't
require any external dependencies. Then install it by running:

```
./geminifox-native --install
```

You should then install the browser extension. You can either get it at the
addon store, or by cloning this repository and adding it to your browser via
the manifest.

=> https://addons.mozilla.org/firefox/addon/geminifox

### System access

The installed binary can perform the following operations:

1. Read and write data to `$XDG_DATA_HOME/geminifox`
2. Open TCP connections to arbitrary hosts and ports

Nothing else is required. If your system supports sandboxing, you can enable
only those two functions

## Building from source

The in-browser part doesn't require any build steps. It can optionally be
checked with tsc.

The native part requires a C compiler supporting C23 and libc supporting
POSIX.1-2017, and `make`. The build should be as simple as running `make` to
obtain a debug version. A release version can be produced with:

```
make clean-all # clean between switching the optimization type is mandatory
make RELEASE=native
```

The pre-built releases in this repo are built with `zig cc` for simple
cross-platform compilation.
