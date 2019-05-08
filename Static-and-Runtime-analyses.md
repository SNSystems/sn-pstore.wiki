Table of Contents
=================

* [clang\-tidy](#clang-tidy)
* [Coverity](#coverity)
* [SonarCloud](#sonarcloud)
* [KLEE](#klee)
  * [Configuring the container](#configuring-the-container)
  * [Running the KLEE tests](#running-the-klee-tests)

# clang-tidy

If clang-tidy is on the path, the host compiler is either clang or gcc and the host OS is *not* Windows, then a set of `-tidy` targets are automatically added to the project produced by cmake.

# Coverity

Assumes that the `cov-build` tool is on the path and that you have the project's token value.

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

# SonarCloud

Assumes that the `build-wrapper-linux-x86-64` and `sonar-scanner` tools are on the PATH and that you've created a login token for the project.

    #!/bin/bash
    set -v
    set -e

    THREADS=4
    BUILD=build_sonar
    OUT_DIR=bw-output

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
       -Dsonar.login=<your-login>

# KLEE

Before starting, take a look at the [official documentation](https://klee.github.io).

    $ docker pull klee/klee
    $ docker run --rm -ti \
        --ulimit='stack=-1:-1' \
        -v <path-to-pstore>:/home/klee/pstore \
        klee/klee

## Configuring the container

The version of cmake that's included in the klee docker image is too old to build pstore so we must remove it and install a new one:

1. Remove the old version of CMake:

       $ sudo apt remove cmake
       $ sudo apt purge --auto-remove cmake

2. Go to the official CMake webpage, then download and extract, and install a more recent version:

       $ sudo apt install wget
       $ wget https://github.com/Kitware/CMake/releases/download/v3.13.1/cmake-3.13.1-Linux-x86_64.sh
       $ sudo mkdir /opt/cmake
       $ sudo sh cmake-3.13.1-Linux-x86_64.sh --prefix=/opt/cmake
       $ export PATH=/opt/cmake/cmake-3.13.1-Linux-x86_64/bin/:$PATH

## Running the KLEE tests

    $ cd <path-to-pstore>
    $ ./utils/make_build.py -o build_klee \
        -D PSTORE_BITCODE=Yes \
        -D PSTORE_DISABLE_UINT128_T=Yes \
        -D CMAKE_C_COMPILER=clang \
        -D CMAKE_CXX_COMPILER=clang++
    $ make -j 4 -C build_klee pstore-klee-run-all