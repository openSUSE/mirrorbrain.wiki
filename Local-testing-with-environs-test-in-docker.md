Prerequisites:
https://github.com/openSUSE/mirrorbrain/wiki/Local-testing-overview#common-prerequisites-for-running-docker-tests-and-environs-tests-in-docker

### Running individual test
```
git clone https://github.com/coryb/osht
git clone https://github.com/openSUSE/mirrorbrain
cd mirrorbrain/t/docker/environs
OSHT_LOCATION=$(pwd)/../../../osht/osht.sh ./01-smoke.sh
```

### Running all tests
```
git clone https://github.com/coryb/osht
git clone https://github.com/openSUSE/mirrorbrain
cd mirrorbrain
OSHT_LOCATION=$(pwd)/../osht/osht.sh make test_environs
```

### Notes: 
https://github.com/openSUSE/mirrorbrain/wiki/Local-testing-overview#common-notes-about-running-docker-tests-and-environs-tests-in-docker