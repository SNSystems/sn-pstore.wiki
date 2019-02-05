== SonarCloud

Assumes that the build-wrapper-macosx-x86 and sonar-scanner tools are on the PATH.

    #!/bin/bash
    set -v
    set -e

    THREADS=4
    BUILD=build_sonar
    OUT_DIR=bw-output

    ./utils/make_build.py -G "Unix Makefiles" -o $BUILD -D PSTORE_COVERAGE=Yes

    # If not using macOS, replace with the appropriate build wrapper tool.
    build-wrapper-macosx-x86 --out-dir $OUT_DIR make -C $BUILD -j $THREADS clean all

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
       -Dsonar.cpd.exclusions='unittests/**/*' \
       -Dsonar.login=<your-login>
