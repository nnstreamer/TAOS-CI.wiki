# The TAOS-CI development roadmap

This is the current plan what will be done by the current development team. Please understand the dates as target estimations, but not as guaranteed dates. Some features might arrive earlier, while other features may need some more time. We are also to happy to help anyone to start working on any of new features.

The roadmap covers the next year and has the following important milestones, which are explained in more detail below. 

# Upcoming Releases


## TAOS-CI 1.2, Dec 2018
- Add a module to support gcov/lgov in plugin-base, [issue #126](https://github.com/nnsuite/TAOS-CI/issues/126)
- Support an encrypter to hide content of configuration files
- Easy installation for sever administrator
- Improve security of audit checker
- ...

## TAOS-CI 1.5, Jan 2019
- Support Android builder (case study: NNStreamer)
- Support gitlab.com
- Support Android package builder


# Past Releases

## TAOS-CI 1.1, Oct 2018
- Added a spelling module, [issue #168](https://github.com/nnsuite/TAOS-CI/issues/168)
- Added a prohibited-words module
- Added a sloccount module
- Added a doxygen build module
- Supported easy-setting with configuration files
- Changed folder structure: replaced 'standalone' with 'taos'
- Added a virtual camera based apptest module for nnstreamer repository
- Refactored to support completely one git-clone procedure
- Supported two-level policy for CPPcheck facility
- Added debian packaging for Ubuntu-based TAOS-CI package

## TAOS-CI 1.0, Aug 2018
- Support a plug-in interface
- Minimize a nonproductive review process
- Provide a test automation (both build and run)
- Prevent a performance regression
- Find bugs at a proper time before merging buggy codes
- Generate a doxygen-based developer manual
- Support modulable facilities with plug-in interface
- Integrate the existing opensource tools easily
- Verify an integrity of a package by supporting 