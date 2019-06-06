# Overview _docker-support_ branch.

- Requires Docker & Docker Compose (that you need to install separetly on Linux) but it's totally optional, you can still develop/deploy without it.
- Includes a new root `package.json` with helper scripts, details below.
- Uses `node:10-alpine` as base image for `api` and `app` containers.
- Spawn `mongo` and `mongo-express` (optional).
- Because of networking for the containers, the app/api cannot run always in localhost when `NODE_ENV != production`. Unfornately I had to change some env config loading code, I detail further below, hopefully I managed to improve it, feel free to comment/change if you wish.
- Replaced `nodemon` with `ts-node-dev` seems to perform much better watching for changes, tested both on Ubuntu and Windows 10.
- Not considered the lambda/function yet, but it's in the todo as ideally if not sending the emails it should at least fallback gracefully for tests.
- I did not do extensive tests to the app yet, but I can assure you that at least passwordless login and google oauth are working as expected, but I didn't go as far as testing the rest of the app features.
- `dotenv` has been implemented on the **app**'s server side,  `next` has been upgraded to `8.1.0` from `8.0.3` the build experience is much smoother now, and I also configured `next.config.js` so that it creates a webpack plugin to substitute `process.env` references with environment variables at compile time (with `dotenv` support too).
- Added `Debug the API` and `Debug the APP` vscode launch tasks for full debugging! :) Note that `Debug the APP` requires the API to already be running.

## New root package.json scripts

To help with development and the docker integration I've created a new `package.json` on the root of the project.

You can now run `yarn install --no-lockfile` to install both `api` and `app` projects.

Run `yarn dev` to monitor dev changes to both projects.

And others detailed below.

## Stage database for development

If you're not DB ready when starting the boilerplate, you can now spawn a `mongo` docker container with `yarn stage:db` on the root of the project that will configure a default database and users.

The [compose file](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/docker-compose.yml#L57) is configured to stage the db with default values, but you can override them with a new root `.env` file (more details below) containing the expected variables to launch a [mongo docker image](https://hub.docker.com/_/mongo/), and `mongo-express`. My recommended stage settings are:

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

Once it starts you need to have `MONGO_URL=mongodb://saas:secret@localhost:27017/saas` connection string on your `api/.env` because the container exposes port `27017` to consume under localhost instead of being on the same network.

**Please note** the `docker-compose.yml` configuration includes a volume for `saas-mongo` that persists data to your local path `/tmp/saas-db` across container restarts.

## Environment/Code Changes

When developing you now don't need to send the env variables with the **app** script because it now also reads `.env` on the app's server-side and uses next.js/webpack to substitute `process.env` in the browser, just run `yarn dev` on the root of the project.

There are some changes but you can run with the original set of keys:

### Modifications to `api/.env`:

1. `COOKIE_DOMAIN` or `PRODUCTION_COOKIE_DOMAIN` and `DEVELOPMENT_COOKIE_DOMAIN` have been added.
2. `MONGO_URL_TEST` is only used if `MONGO_URL` is not set and `NODE_ENV !== 'production'`.
3. `URL_API` added but `DEVELOPMENT_URL_API` and `PRODUCTION_URL_API` can still be used.
4. `URL_APP` added but `DEVELOPMENT_URL_APP` and `PRODUCTION_URL_APP` can still be used.
5. All other not UPPERCASED keys are still supported.

See [**api**'s consts](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/api/server/consts.ts) changes here.

### Example `api/.env`:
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
4. Added a `.env.blueprint` file to determine the variables that should be available on the next app.

See [see **app**'s consts](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/app/lib/consts.ts)  changes here.

### Example `app/.env`:
```
GA_TRACKING_ID=UA-xxxxxxxxx-x
STRIPEPUBLISHABLEKEY=pk_test_xxxxxxxxxxxxxxx
BUCKET_FOR_POSTS=xxxxxx
BUCKET_FOR_TEAM_AVATARS=xxxxxx
LAMBDA_API_ENDPOINT=xxxxxxapi
URL_APP=http://localhost:3000
URL_API=http://localhost:8000
```

### Example `app/.env.blueprint`:
```
# This file determines the process.env variables the
# app requires the next.js compiler to replace the output.
# Limit the use of process.env to the ./lib/consts module 
# and do not set any values here as they will be ignored.

STRIPEPUBLISHABLEKEY=
BUCKET_FOR_POSTS=
BUCKET_FOR_TEAM_AVATARS=
LAMBDA_API_ENDPOINT=
URL_APP=
URL_API=
GA_TRACKING_ID=
DEVELOPMENT_URL_API=
DEVELOPMENT_URL_APP=
PRODUCTION_URL_API=
PRODUCTION_URL_APP=
PORT=
PORT_API=
API_PORT=
StripePublishableKey=
```

**Please note**, the code changes handle both UPPERCASE and original, as well as defaults so it runs even if no env variables are sent at all.

### Example new root `.env`
This file is optional and only if you would like to use `docker-compose` to spawn staging and production images of the project.

```
# compose
COMPOSE_TAG_NAME=stage

# common to api and app (build and run)
LOG_LEVEL=notice
NODE_ENV=development
URL_APP=http://app.saas.localhost:3000
URL_API=http://api.saas.localhost:8000
API_PORT=8000
APP_PORT=3000

# api (run)
MONGO_URL=mongodb://saas:secret@saas-mongo:27017/saas
SESSION_NAME=saas.localhost.sid
SESSION_SECRET=3NvS3Cr3t!
COOKIE_DOMAIN=.saas.localhost
GOOGLE_CLIENTID=
GOOGLE_CLIENTSECRET=
AMAZON_ACCESSKEYID=
AMAZON_SECRETACCESSKEY=
EMAIL_SUPPORT_FROM_ADDRESS=
MAILCHIMP_API_KEY=
MAILCHIMP_REGION=
MAILCHIMP_SAAS_ALL_LIST_ID=
STRIPE_TEST_SECRETKEY=
STRIPE_LIVE_SECRETKEY=
STRIPE_TEST_PUBLISHABLEKEY=
STRIPE_LIVE_PUBLISHABLEKEY=
STRIPE_TEST_PLANID=
STRIPE_LIVE_PLANID=
STRIPE_LIVE_ENDPOINTSECRET=

# app (build and run)
STRIPEPUBLISHABLEKEY=
BUCKET_FOR_POSTS=
BUCKET_FOR_TEAM_AVATARS=
LAMBDA_API_ENDPOINT=
GA_TRACKING_ID=

# mongo config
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

## Testing/Staging with Docker

Whenever you change dependencies, or refactor, you can now build isolated images with the current state of the project, or for example if you don't want to install all the dependencies on the host you can use this workflow to build the whole project.

Create the new root `.env` file (as shown above) and then run `yarn stage` on the project root to build the images, and then `yarn stage:start` to start the containers. The app will be available on http://app.saas.localhost:3000. 

On another shell run `yarn stage:stop` and `yarn stage:clean` to stop all the container and clean them.

With the containers running you can also `sh` into them by running `yarn sh:api` or `yarn sh:app`, there are other scripts, please have a look at the new root [project.json](https://github.com/pnmcosta/saas-boilerplate/blob/docker-support/package.json).

## Production with Docker/Kubernetes

It's a TODO, I've included some scripts in each of the projects that allow you to build a optimized production image, but I wouldn't recommend using it for now.

## Known Issues

* ~~[Docker build Next.js app env variables](https://stackoverflow.com/questions/56459243/docker-compose-build-time-args-from-file)~~ - **RESOLVED** see [answer](https://stackoverflow.com/a/56480324/271433).