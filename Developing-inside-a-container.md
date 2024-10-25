If you wish to do your development in a docker container, you can run the following on a system which has Docker available:
```
docker pull ghcr.io/dune-daq/nightly-release-alma9:development_v5  # Gets an image containing the most recent successful nightly release
docker run -it --name my-dev-container -v $PWD:$PWD -w $PWD ghcr.io/dune-daq/nightly-release-alma9:development_v5
```
and then once inside the container, you can develop normally, with the caveat that the only nightly available will be the one associated with the image. When you're done developing, you can exit out of the container, and if you want to pick up where you left off, you can use the standard Docker commands:
```
docker start my-dev-container
docker attach my-dev-container
```
Note, of course, that you can choose a different (and possibly better) name than `my-dev-container`.
