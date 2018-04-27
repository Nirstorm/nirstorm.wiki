# Coding workflow

We try to follow a doc-driven and test-driven development approach. 
A good start is to write a dedicated wiki page describing the process one is about to code. 
It should specify at least:
- what the process is doing
- the reference publications if any
- the description of data inputs and outputs
- the description of input parameters

Then unit tests can be put in [nirstorm/test](https://github.com/Nirstorm/nirstorm/tree/master/test).
All tests regarding one process should be put in the same file. Each unit tests in this file should be as minimal as possible and involve the smallest possible data set. It is highly recommended to forge test data within unit tests (as opposed to expect data to be downloaded or provided by the user). Refer to these [matlab guidelines on unit testing](https://www.mathworks.com/help/matlab/matlab-unit-test-framework.html).

# Naming conventions

_Code for others before coding for yourself._

_Write code as if a crazy maniac will review it_

- only lower case alphanumericals and underscore for mutable variable and function names. However, we tend to comply with brainstorm coding style when brainstorm-specific code is used, eg `function OutputFiles = Run(sProcess, sInput)`
- upper case to indicate that a variable is a constant (should be immutable). This is typically used to define enum: 
```
my_enum.CHOICE_1 = 0
my_enum.CHOICE_2 = 1
```
- we try to limit to 80 chars/line when possible
- explicit variable and function names, eg avoid one-letter variable like `w = 100`, use instead `weight = 100`. Even for counters, it is better to use `isample`, `ivertex` than `ii`, `j`, `k`...

# File organization

- **`bst_plugin`** -- all processes and functions to be installed into brainstorm
- **`bst_plugin`**`/MANIFEST` -- defines all files to install (every file not in MANIFEST will be ignored during installation)
- **`bst_plugin`**`/VERSION` -- contains the version label 
- **`dist_tools`** -- installation-specific tools
- **`scripts`** -- contains stand-alone scripts (not installed), especially to reproduce tutorials
- **`test`** -- unit tests
- `LICENSE`
- `nst_install.m` -- installation script, eg `nst_install('link', 'debug')`
- `nst_uninstall.m` -- uninstall the current version of nirstorm. It is used automatically at the beginning of 
- `nst_install` to ensure that only one version of nirtorm is installed.
- `run_tests.m` -- to run unit tests available in **`test`**
- `test_suite_bak.m -- deprecated
