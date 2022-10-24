# Automated Testing

# Unit Tests

Unit tests are managed by Jest and as of now are not implemented.

# End-to-end Tests

For this section, secrets must be set as defined in [Secrets](Secrets%20c62f8d8eba244e9196e19455e7d894c3.md).

E2E tests are managed by cypress and can be run from inside the `lumium-space` directory with 

```bash
yarn run cypress:test
```

The interactive test runner can be opened with 

```bash
yarn run cypress:open
```

That however, requires the frontend and api servers to be started manually.