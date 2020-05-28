### Local testing strategies:
* Local python tests for mb utility:

Currently very limited testing added, run with:
`make test_mb`
* [Local testing with docker](https://github.com/openSUSE/mirrorbrain/wiki/Local-testing-with-docker):

Advanced testing scenarios for configuring and starting apache and postgres service and basic mirrorbrain fullstack workfows. Uses --privileged flag for starting containers.
* Local environs test

Advanced testing scenarios for configuring and starting apache, postgres and rsync services and basic fullstack mirrorbrain workflows. The script can be executed in [docker](https://github.com/openSUSE/mirrorbrain/wiki/Local-testing-with-environs-in-docker) or services can be started on [local machine](https://github.com/openSUSE/mirrorbrain/wiki/Local-testing-with-environs-on-local-machine) as well (doesn't need root access).

### Common prerequisites for running docker tests and environs tests in docker:
1. Command `docker info` can be executed as current user (doesn't require sudo). (See https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user).
2. The tests are scripts which rely on relative path in shebang (a comment in first line of the script) to setup container properly. So they must be started with t/docker/environs directory as current.
3. To simplify workflow on the host - the tests rely on osht.sh script, which provides TAP (Test Anything Protocol) functionality in bash. It is used to make sure that all required steps for tests are properly completed.
E.g. just `git clone https://github.com/coryb/osht ~/osht` or use any preferred location and then set environment variable `OSHT_LOCATION=~/osht/osht.sh`


### Common notes about running docker tests and environs tests in docker:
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
