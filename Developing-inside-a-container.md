If you wish to do your development in a docker container, you can run the following on a system which has Docker available:
```
docker pull ghcr.io/dune-daq/nightly-release-alma9:development_v5  # Gets an image containing the most recent successful nightly release
docker run -it --name my-dev-container -v $PWD:$PWD -w $PWD ghcr.io/dune-daq/nightly-release-alma9:development_v5
```
and then once inside the container, you can develop normally, with the caveat that the only nightly available will be the one associated with the image. 