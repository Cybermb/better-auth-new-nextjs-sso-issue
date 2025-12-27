# Reproduction repo for `better-auth` sso login issue

When signing in using a social provider via the client library (not a server action), an error is thrown during the callback phase

## To reproduce

1. Clone the reproduction repository.

2. Set the required environment variables.

3. Run the development server.

4. Click the sign-in button.

5. Authenticate using GitHub (also reproducible with Google and Discord).

6. Observe the error after redirect.

# Create T3 App

This is a [T3 Stack](https://create.t3.gg/) project bootstrapped with `create-t3-app`.
