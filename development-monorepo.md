# How to development deep-foundation monorepo?

### Local version

1. clone https://github.com/deep-foundation/dev repo

`git clone https://github.com/deep-foundation/dev.git && cd dev`

2. install dev monorepo dependencies, then fetch and install `./packages/` submodules

`npm ci && npm run packages`

3. install and run docker from https://docs.docker.com/engine/install/

4. run Deep.Case development environment in develop mode

`npm run local`

5. open Deep.Case application on server http://localhost:3007/