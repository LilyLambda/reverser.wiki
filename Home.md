# Docker for Painless & Reliable Continuous Integration
Women Who Code, August 2, 2017

## Who am I?
- Lily Lambda
- llambda *at* juniper.net
- I do software automation at Juniper Networks.

## Why use a CI system?
- To give automatic feedback on code health and quality, as close to the introduction of the bug as possible.
- To enforce a clear model of sharing between environments and projects, via reproducible artifacts.
- To decrease the mean time to repair.
- To reduce the risk of code modifications in later environments.

## `README.md`
- Title is name of repo
- Build badges increase visibility
- Build & run with Docker, the definitive way
- Develop on Mac, for convenience

## Code structure
- Following convention of the language
- Vendor directory and files, absolutely required for versioning Go dependencies precisely
- Unit tests

## `Dockerfile`
- Note the golang container for building
- Makes tests more reproducible

## `Dockerfile.prod`
- Note this is straight alpine
- Makes sharing fast & light
- Reduces security footprint
- One artifact to move through all environments

## Dockerhub.com
- See [container tags](https://hub.docker.com/r/lilylambda/reverser/tags/).
- Other container registries are better, for example Amazon ECR

## CircleCI tour
- See [build history](https://circleci.com/gh/LilyLambda/reverser)
- Check out [build #31](https://circleci.com/gh/LilyLambda/reverser/31)
- View the test summary at the top right
- View the [artifacts page](https://circleci.com/gh/LilyLambda/reverser/31#artifacts/containers/0)
- View the CLI output
- View the [build timing feature](https://circleci.com/gh/LilyLambda/reverser/31#build-timing/containers/0)
- Note that you can rebuild w/ SSH access

## What are the goals of the build?
- Compile code
- Build the dev container
- Run the tests inside the dev container. WHY? Because Isolation & Reproducibility!
- Move the binary into an empty container and call that prod.
- Save test & coverage artifacts
- Notify result on slack

## Interactive tour of latest [config.yml](https://github.com/LilyLambda/reverser/blob/master/.circleci/config.yml)