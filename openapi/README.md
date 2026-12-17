# Open API Generation

This sample shows how to use Ktor's OpenAPI tooling.

The build is configured to use the OpenAPI extension from Ktor's Gradle plugin, and there is an endpoint for serving the documentation using the [OpenAPI](https://ktor.io/docs/server-openapi.html) Ktor plugin.

## Google OAuth setup

The sample's authenticated routes use Google OAuth. To exercise them, create a Google OAuth web application client as described in the [Ktor OAuth guide](https://ktor.io/docs/server-oauth.html), registering `http://localhost:8080/callback` as an authorized redirect URI.

Set the following environment variables before starting the application:

- `GOOGLE_CLIENT_ID`: the OAuth client ID.
- `GOOGLE_CLIENT_SECRET`: the OAuth client secret.

Keep the client secret outside version control. Then run the sample from this directory with `./gradlew run` and open `http://localhost:8080/login` to start the authentication flow.
