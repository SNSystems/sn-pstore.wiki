## Table of Contents

* [clang\-tidy](#clang-tidy)
* [Coverity](#coverity)
* [SonarCloud](#sonarcloud)
* [KLEE](#klee)
  * [Configuring the container](#configuring-the-container)
  * [Running CMake](#running-cmake)
  * [Running KLEE](#running-klee)
* [AFL Fuzzer](#afl-fuzzer)
  * [Fuzzing pstore binaries](#fuzzing-pstore-binaries)
    * [pstore\-write](#pstore-write)
    * [pstore\-dump](#pstore-dump)
    * [pstore\-json](#pstore-json)

# clang-tidy

If clang-tidy is on the path, the host compiler is either clang or gcc and the host OS is *not* Windows, then a set of `-tidy` targets are automatically added to the project produced by cmake.

# Coverity

Assumes that the `cov-build` tool is on the path and that you have the project's token value.

~~~~bash
#!/bin/bash
# stop on first error
set -e
set -o verbose

./utils/make_build.py -G Ninja -D PSTORE_EXAMPLES=Yes -o build_coverity
cd build_coverity
cov-build --dir cov-int ninja
tar czvf pstore.tgz cov-int
curl \
    --form token=<token> \
    --form email=<your-e-mail> \
    --form file=@pstore.tgz \
    --form version=`git rev-parse HEAD` \
    https://scan.coverity.com/builds?project=SNSystems%2Fpstore
~~~~

# SonarCloud

Assumes that the `build-wrapper-linux-x86-64` (downloaded from [here](https://sonarcloud.io/static/cpp/build-wrapper-linux-x86.zip )) and `sonar-scanner` (see [this page](https://sonarcloud.io/documentation/analysis/scan/sonarscanner/)) tools are on the PATH and that you've created a login token for the project.

~~~~bash
#!/bin/bash
set -v
set -e

THREADS=4
BUILD=build_sonar
OUT_DIR=bw-output
LOGIN=<your-login>

./utils/make_build.py \
    -G "Unix Makefiles" \
    -o $BUILD \
    -D PSTORE_COVERAGE=Yes \
    -D PSTORE_EXAMPLES=Yes

# If not using Linux, replace with the appropriate build wrapper tool.
build-wrapper-linux-x86-64 \
    --out-dir $OUT_DIR 
    make -C $BUILD -j $THREADS clean all

pushd build_sonar
find . -name \*.gcno -exec gcov {} \;
popd

sonar-scanner -X \
    -Dsonar.cfamily.build-wrapper-output=$OUT_DIR \
    -Dsonar.cfamily.gcov.reportsPath=$BUILD \
    -Dsonar.cfamily.threads=$THREADS \
    -Dsonar.coverage.exclusions='system_tests/**/*' \
    -Dsonar.cpd.exclusions='unittests/**/*,examples/**/*' \
    -Dsonar.exclusions='build_*/**/*,3rd_party/**/*' \
    -Dsonar.host.url=https://sonarcloud.io \
    -Dsonar.login=$LOGIN \
    -Dsonar.organization=snsystems \
    -Dsonar.projectKey=SNSystems_pstore \
    -Dsonar.projectName=pstore \
    -Dsonar.projectVersion=`git rev-parse HEAD` \
    -Dsonar.sourceEncoding=UTF-8 \
    -Dsonar.sources=./include,./lib,./examples \
    -Dsonar.tests=./system_tests,./unittests
~~~~

# KLEE

Before starting, take a look at the [official documentation](https://klee.github.io).

~~~~bash
$ cd <path-to-pstore>
$ docker pull klee/klee:1.4.0
$ docker run --rm -ti \
    --ulimit="stack=-1:-1" \
    -v "$(PWD):/home/klee/pstore" \
    klee/klee:1.4.0
~~~~

## Configuring the container

The version of cmake that's included in the klee docker image is too old to build pstore so we must remove it and install a new one:

1. Remove the old version of CMake:

   ~~~~bash
   $ sudo apt remove cmake
   $ sudo apt purge --auto-remove cmake
   ~~~~

2. Go to the official CMake webpage, then download and extract, and install a more recent version:

   ~~~~bash
   $ sudo apt install wget
   $ wget https://github.com/Kitware/CMake/releases/download/v3.13.1/cmake-3.13.1-Linux-x86_64.sh
   $ sudo mkdir /opt/cmake
   $ sudo sh cmake-3.13.1-Linux-x86_64.sh --prefix=/opt/cmake
   $ export PATH=/opt/cmake/cmake-3.13.1-Linux-x86_64/bin/:$PATH
   ~~~~

## Running CMake

We must run cmake with some additional switches to configure the build properly when running KLEE:

~~~~bash
$ cd /home/klee/pstore
$ ./utils/make_build.py -o build_klee \
    -D PSTORE_EXCEPTIONS=No \
    -D PSTORE_BITCODE=Yes \
    -D PSTORE_DISABLE_UINT128_T=Yes
~~~~

These options have the following effect:

Option | Description
------------ | -------------
`PSTORE_EXCEPTIONS=No` | This option controls whether exceptions are enabled in the pstore build. KLEE doesn't have full exception-handling support, so we compile without. (Note that exceptions are always disabled when building pstore inside LLVM.)
`PSTORE_BITCODE=Yes` | Enables an additional set of targets for the pstore libraries which are compiled to LLVM bitcode as required by KLEE.
`PSTORE_DISABLE_UINT128_T=Yes` | In a standard build, pstore uses the compiler’s native `__int128_t` support if available (as it is in the KLEE clang build). However, we'd like to test our internal implementation. This switch disables use of the native type.

## Running KLEE

~~~~bash
$ make -j 4 -C build_klee pstore-klee-run-all
~~~~

# AFL Fuzzer

1. Install [AFL](http://lcamtuf.coredump.cx/afl/)

  ~~~~bash
  $ sudo apt install afl-clang
  ~~~~

2. Build pstore using the AFL compiler

  ~~~~bash
  $ ./utils/make_build.py -G Ninja \
      -o build_fuzz \
      -D CMAKE_CXX_COMPILER=$(which afl-clang++) \
      -D CMAKE_C_COMPILER=$(which afl-clang) \
      -D PSTORE_POSIX_SMALL_FILES=Yes \
      -D PSTORE_CRC_CHECKS_ENABLED=No \
      -D PSTORE_SIGNATURE_CHECKS_ENABLED=No
  $ ninja -C build_fuzz
  ~~~~
  
Note that we're explicitly setting two variables in the pstore build: `PSTORE_POSIX_SMALL_FILES` and `PSTORE_CRC_CHECKS_ENABLED`. 

- `PSTORE_POSIX_SMALL_FILES` forces pstore to create files that are large enough for just the data that they contain. When this setting is off, store files extent to the next "segment" boundary so are always a multiple of 4Mb. This mimics the behavior of the Windows memory manager on POSIX platforms. 
- Setting the `PSTORE_CRC_CHECKS_ENABLED` variable to off weakens an early integrity check that the library performs on the validity of some of the file’s data structures. This provides an easier and more effective target for AFL to fuzz.
- `PSTORE_SIGNATURE_CHECKS_ENABLED` is similar to the CRC-checks setting. Some of the file's data structures contain magic signature values which are used to check that the data appears to be reasonable. Disabling these checks makes for more effective fuzzing.

## Fuzzing pstore binaries

### pstore-write

Create the initial test case:

~~~~bash
$ cd build_fuzz
$ mkdir afl
$ cd afl
$ mkdir input
$ ../bin/pstore-write -a k,v input/db.db
~~~~

Run the fuzzer:

~~~~bash
$ afl-fuzz -i input -o output -- ../bin/pstore-write -a key,value @@
~~~~

When you can’t reproduce a crash found by afl-fuzz, the most likely cause is
that you are not setting the same memory limit as used by the tool. Try:

~~~~bash
$ LIMIT_MB=50
$ ( ulimit -Sv $[LIMIT_MB << 10]; ./build_fuzz/bin/pstore-write -a key,value ... )
~~~~

### pstore-dump

Create an initial test case as above:

~~~~bash
$ cd build_fuzz
$ mkdir afl
$ cd afl
$ mkdir input
$ ../bin/pstore-write -a k,v input/db.db
~~~~

Run the fuzzer:

~~~~bash
$ afl-fuzz -i input -o output -- ../bin/pstore-dump --all @@
~~~~

### pstore-json

~~~~bash
afl-fuzz -x /usr/share/afl/dictionaries/json.dict \
    -i input -o output -t 200 -- \
    ./build_fuzz/pstore-json @@
~~~~