Maid uses preprocessor defines to communicate with the C and C++ programs being compiled with it. Below are a list of the current defines, and their values.
* `MAID_DEBUG` - Defined only when the package is being compiled in debug mode.
* `MAID_PACKAGE_NAME` - The `name` field of the package.
* `MAID_PACKAGE_VERSION` - The `version` field of the package.

All defines relating to the package only apply to that package's source code, and when being compiled as a library for another package, does not inherit those values. With an exception: `MAID_DEBUG` still applies.