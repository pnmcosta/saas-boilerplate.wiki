# Overview _docker-support_ branch.

- Requires Docker & Docker Compose (that you need to install separetly on Linux).
- Includes a new root `package.json` with helper scripts, details below.
- Uses `node:10-alpine` as base image for `api` and `app` containers.
- Spawn `mongo` and `mongo-express` (optional).
- Because of networking the containers, the app/api cannot run always in localhost when `NODE_ENV != production`. Unfornately I had to change some env config loading code, I detail further below, hopefully I managed to improve it, feel free to comment/change if you wish.
- Replaced `nodemon` with `ts-node-dev` seems to perform much better watching for changes, tested both on Ubuntu and Windows 10.
- Not considered the lambda/function yet, but it's in the todo as ideally if not sending the emails it should at least fallback gracefully for tests.
- I did not do extensive tests to the app yet, but I can assure you that at least passwordless login and google oauth are working as expected, but I didn't go as far as testing the rest of the app features.

## New root package.json scripts

To help with development and the docker integration I've created a new `package.json` on the root of the project.

You can now run `yarn install --no-lockfile` to install both `api` and `app` projects.

Run `yarn dev` to monitor dev changes to both projects.

And others detailed below.

## Spawn `saas` database

If you're not DB ready when starting the boilerplate, you can now spawn a `mongo` docker container with `yarn start:db` on the root of the project that will configure a default database and users.

This requires that you have configured the root `.env` file  with the expected variables to launch a [mongo docker image](https://hub.docker.com/_/mongo/), and `mongo-express` variables too. My recommended dev settings are:

```
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=supersecret
MONGO_INITDB_DATABASE=saas
MONGO_NON_ROOT_USERNAME=saas
MONGO_NON_ROOT_PASSWORD=secret

# mongo-express config
ME_CONFIG_MONGODB_SERVER=saas-mongo
ME_CONFIG_MONGODB_ADMINUSERNAME=root
ME_CONFIG_MONGODB_ADMINPASSWORD=supersecret
```

**Please note** you have to configure the `.env` files because the compose file requires them to build properly, read more below, and that the `docker-compose.yml` configuration includes a volume for `saas-mongo` that persists data on your local path `/tmp/saas-db` across container restarts.

## Environment/Code Changes

When developing you still need to send the env variables with the **app** script because it doesn't actually read it's `.env` file but the `docker-compose.yml` file requires it, configure them as in the initial guide with the following changes:

### Added to `api/.env`:
```
PRODUCTION_COOKIE_DOMAIN=.async-await.com

DEVELOPMENT_URL_APP=http://localhost:3000
DEVELOPMENT_URL_API=http://localhost:8000
DEVELOPMENT_COOKIE_DOMAIN=localhost
```

### Removed/unused from `app/.env`:
```
PRODUCTION_URL_APP=https://saas-app.async-await.com
PRODUCTION_URL_API=https://saas-api.async-await.com
```

### Added to `app/.env`:
```
URL_APP=http://localhost:3000
URL_API=http://localhost:8000
```

**Please note**, the code changes to the [**app**'s env](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/app/lib/env.ts) still set the absolute defaults so it runs even if no env variables are sent.

## Testing/Staging with Docker

Whenever you change dependencies, or refactor, you can now build isolated images with the current state of the project, or for example if you don't want to install all the dependencies on the host you can use this workflow to build the whole project.

Run `yarn build` on the project root to build the images, and then `yarn start` to start the containers. The app will be available on http://app.saas.localhost:3000. 

On another shell run `yarn stop` and `yarn clean` to stop all the container and clean them.

I recommend you don't purge the dangling images as they are the build stages, but if you do any depency changes to the projects run `yarn clean:dangling` before building/starting again to remove the dangling images and free some disk space.

With the containers running you can also `sh` into them by running `yarn sh:api` or `yarn sh:app`.

## Production with Docker/Kubernetes

It's a TODO, I've included some scripts in each of the projects that allow you to build a optimized production image, but I wouldn't recommend using it for now.