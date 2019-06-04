# Overview _docker-support_ branch.

- Requires Docker & Docker Compose (that you need to install separetly on Linux).
- Includes a new root `package.json` with helper scripts, details below.
- Uses `node:10-alpine` as base image for `api` and `app` containers.
- Spawn `mongo` and `mongo-express` (optional).
- Because of networking for the containers, the app/api cannot run always in localhost when `NODE_ENV != production`. Unfornately I had to change some env config loading code, I detail further below, hopefully I managed to improve it, feel free to comment/change if you wish.
- Replaced `nodemon` with `ts-node-dev` seems to perform much better watching for changes, tested both on Ubuntu and Windows 10.
- Not considered the lambda/function yet, but it's in the todo as ideally if not sending the emails it should at least fallback gracefully for tests.
- I did not do extensive tests to the app yet, but I can assure you that at least passwordless login and google oauth are working as expected, but I didn't go as far as testing the rest of the app features.
- `dotenv` has been implemented on the **app**'s server side, a isomorphic `consts` module has been added too.
- `next` has been upgraded to `8.1.0` from `8.0.3` build experience is much smoother now, this new version requires `NODE_ENV` to be sent when building too.
- Added `Debug the API` and `Debug the APP` vscode launch tasks for full debugging! :) Note that `Debug the APP` requires the API to already be running.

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

When developing you now don't need to send the env variables with the **app** script because it now also reads `.env` on the app's server-side with `dotenv`, just run `yarn dev` on the root of the project.

There are some changes but you can run with the original set of keys:

### Modifications to `api/.env`:

1. `COOKIE_DOMAIN` or `PRODUCTION_COOKIE_DOMAIN` and `DEVELOPMENT_COOKIE_DOMAIN` have been added.
2. `MONGO_URL_TEST` is only used if `MONGO_URL` is not set and `NODE_ENV !== 'production'`.
3. `URL_API` added but `DEVELOPMENT_URL_API` and `PRODUCTION_URL_API` can still be used.
4. `URL_APP` added but `DEVELOPMENT_URL_APP` and `PRODUCTION_URL_APP` can still be used.
5. All other not UPPERCASED keys are still supported.

See [**api**'s consts](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/api/server/consts.ts) changes here.

### New example `api/.env`:
```
# Used in api/server/app.ts
MONGO_URL=mongodb://saas:secret@localhost:27017/saas
SESSION_NAME=saas.sid
SESSION_SECRET=xxxx

# Used in api/server/google.ts
GOOGLE_CLIENTID=xxxxx
GOOGLE_CLIENTSECRET=xxxxxx

# Used in api/server/aws-s3.ts and api/server/aws-ses.ts
AMAZON_ACCESSKEYID=xxxxxx
AMAZON_SECRETACCESSKEY=xxxxxx

# Used in api/server/models/Invitation.ts and api/server/models/User.ts
EMAIL_SUPPORT_FROM_ADDRESS=xx@xx.xx

# Used in api/server/mailchimp.ts
MAILCHIMP_API_KEY=xxxxxx
MAILCHIMP_REGION=xxxx
MAILCHIMP_SAAS_ALL_LIST_ID=xxxxxx

# All env variables above this line are needed for successful user signup

# Used in api/server/stripe.ts
STRIPE_TEST_SECRETKEY=sk_test_xxxxxx
STRIPE_LIVE_SECRETKEY=sk_live_xxxxxx

STRIPE_TEST_PUBLISHABLEKEY=pk_test_xxxxxx
STRIPE_LIVE_PUBLISHABLEKEY=pk_live_xxxxxx

STRIPE_TEST_PLANID=plan_xxxxxx
STRIPE_LIVE_PLANID=plan_xxxxxx

STRIPE_LIVE_ENDPOINTSECRET=whsec_xxxxxx

# Optionally determine the URL
URL_APP=http://localhost:3000
URL_API=http://localhost:8000
COOKIE_DOMAIN=localhost
```

### Modifications to `app/.env`:

1. `URL_API` added but `DEVELOPMENT_URL_API` and `PRODUCTION_URL_API` can still be used.
2. `URL_APP` added but `DEVELOPMENT_URL_APP` and `PRODUCTION_URL_APP` can still be used.
3. All other not UPPERCASED keys are still supported.

See [see **app**'s consts](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/app/lib/consts.ts)  changes here.

### New example `app/.env`:
```
GA_TRACKING_ID=UA-xxxxxxxxx-x
STRIPEPUBLISHABLEKEY=pk_test_xxxxxxxxxxxxxxx
BUCKET_FOR_POSTS=xxxxxx
BUCKET_FOR_TEAM_AVATARS=xxxxxx
LAMBDA_API_ENDPOINT=xxxxxxapi
URL_APP=http://localhost:3000
URL_API=http://localhost:8000
```

**Please note**, the code changes handle both UPPERCASE and original, as well as defaults so it runs even if no env variables are sent at all.

## Testing/Staging with Docker

Whenever you change dependencies, or refactor, you can now build isolated images with the current state of the project, or for example if you don't want to install all the dependencies on the host you can use this workflow to build the whole project.

Run `yarn build` on the project root to build the images, and then `yarn start` to start the containers. The app will be available on http://app.saas.localhost:3000. 

On another shell run `yarn stop` and `yarn clean` to stop all the container and clean them.

I recommend you don't purge the dangling images as they are the build stages, but if you do any depency changes to the projects run `yarn clean:dangling` before building/starting again to remove the dangling images and free some disk space.

With the containers running you can also `sh` into them by running `yarn sh:api` or `yarn sh:app`.

## Production with Docker/Kubernetes

It's a TODO, I've included some scripts in each of the projects that allow you to build a optimized production image, but I wouldn't recommend using it for now.