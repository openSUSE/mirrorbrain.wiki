### Warning:
These docker tests require --privileged flag (to start services within containers), which means that theoretically docker tests can affect host environment.

### Prerequisites:
1. To acknowledge danger of starting docker containers with `--privileged` flag - the test require PRIVILEGED_TESTS environment variable to be set in the environment. (See warning above).
2. Command `docker info` can be executed as current user (doesn't require sudo). (See https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
3. To simplify workflow on the host - the tests rely on osht.sh script, which provides TAP (Test Anything Protocol) functionality in bash. It is used to make sure that all required steps for tests are properly completed.
E.g. just `git clone https://github.com/coryb/osht ~/osht` or use any preferred location and then set environment variable `OSHT_LOCATION=~/osht/osht.sh`

4. The tests are scripts which rely on relative path in shebang (a comment in first line of the script) to setup container properly. So they must be started with `t/docker` directory as current

### Running individual test
```
git clone git clone https://github.com/coryb/osht
git clone https://github.com/openSUSE/mirrorbrain
cd mirrorbrain/t/docker
PRIVILEGED_TESTS=1 OSHT_LOCATION=$(pwd)/../../../osht/osht.sh ./01-smoke.sh
```

### Running all tests
```
git clone git clone https://github.com/coryb/osht
git clone https://github.com/openSUSE/mirrorbrain
cd mirrorbrain
PRIVILEGED_TESTS=1 OSHT_LOCATION=$(pwd)/../osht/osht.sh make test_docker
```

### Notes: 
1. The docker container have mirrorbrain's source directory mapped. This way it will use all local recent changes. One may need to delete local `build` and `install` folders, so they don't interfere with container. (TODO: use custom `build` and `install` directory within container).
2. As an example of setup of docker testing environment one can as well use CI script:
https://github.com/openSUSE/mirrorbrain/blob/opensuse/.circleci/config.yml#L24
3. As an example of typical tests logs one can use CI environment:
https://app.circleci.com/pipelines/github/openSUSE/mirrorbrain
4. It is possible to 'Rerun Test with SSH' in CircleCI, then connect to actual testing CI environment for troubleshooting.
5. The docker container is automatically removed on test completion. If troubleshooting is required - set environment variable `PAUSE_ON_FAILURE=1`, so container removal will be postponed:

```shell1
> PRIVILEGED_TESTS=1 PAUSE_ON_FAILURE=1 ./01-smoke.sh
...
bash: line 3: mkdri: command not found
# ERROR: lib/test-in-container-systemd.sh at line 91
not ok 1 - IS $ret == 0 # test execution
Test failed, press any key to finish
```
And it is possible to login into the container in another terminal:
```shell2
> docker exec -it mb.localtest.01-smoke.sh bash
465a24d70d86:/ # cd /opt/project/
465a24d70d86:/opt/project #
```

6. The first run can take some time to build testing image. Further runs will reuse that image. Use docker commands from time to time to remove/rebuild the cached image.