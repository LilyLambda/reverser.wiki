Why use a CI system?
- To give automatic feedback on code health and quality, as close to the introduction of the bug as possible.
- To enforce a clear model of sharing between environments and projects, via reproducible artifacts.
- To decrease the mean time to repair.
- To reduce the risk of code modifications in later environments.

`README.md`
- Title & build badge
- Build & run with Docker, the definitive way
- Develop on Mac, for convenience

Code structure
- Following convention of the language
- Vendor directory and files, absolutely required for versioning Go dependencies precisely
- Unit tests

`Dockerfile`
- Note the golang container for building
- Makes tests more reproducible

`Dockerfile.prod`
- Note this is straight alpine
- Makes sharing fast & light
- Reduces security footprint
- One artifact to move through all environments

CircleCI tour

Registry tour

What are the goals of the build?
- Compile code
- Build the dev container
- Run the tests inside the dev container. WHY? Because Isolation!
- Move the binary into an empty container and call that prod.
- Notify result on slack
