## Table of Contents

* [clang\-tidy](#clang-tidy)
* [Coverity](#coverity)
* [SonarCloud](#sonarcloud)
* [KLEE](#klee)
  * [Configuring the container](#configuring-the-container)
  * [Running CMake](#running-cmake)
  * [Running KLEE](#running-klee)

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

Assumes that the `build-wrapper-linux-x86-64` (downloaded from [here](https://sonarcloud.io/static/cpp/build-wrapper-linux-x86.zip )) and `sonar-scanner` tools are on the PATH and that you've created a login token for the project.

~~~~bash
#!/bin/bash
set -v
set -e

THREADS=4
BUILD=build_sonar
OUT_DIR=bw-output
LOGIN=<your-login>

./utils/make_build.py -G "Unix Makefiles" -o $BUILD -D PSTORE_COVERAGE=Yes

# If not using Linux, replace with the appropriate build wrapper tool.
build-wrapper-linux-x86-64 --out-dir $OUT_DIR make -C $BUILD -j $THREADS clean all

pushd build_sonar
find . -name \*.gcno -exec gcov {} \;
popd

sonar-scanner -X \
   -Dsonar.cfamily.gcov.reportsPath=$BUILD \
   -Dsonar.projectKey=SNSystems_pstore \
   -Dsonar.projectVersion=`git rev-parse HEAD` \
   -Dsonar.host.url=https://sonarcloud.io \
   -Dsonar.cfamily.threads=$THREADS \
   -Dsonar.cfamily.build-wrapper-output=$OUT_DIR \
   -Dsonar.organization=snsystems \
   -Dsonar.sources=. \
   -Dsonar.exclusions='build_*/**/*,3rd_party/**/*' \
   -Dsonar.cpd.exclusions='unittests/**/*,examples/**/*' \
   -Dsonar.login=$LOGIN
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
3. 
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
