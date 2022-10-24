# Unit Tests

Unit tests are managed by Jest and as of now are not implemented.

# End-to-end Tests

E2E tests are managed by cypress and can be run from inside the `lumium-space` directory with 

```bash
yarn run cypress:test
```

The interactive test runner can be opened with 

```bash
yarn run cypress:open
```

That however, requires the frontend and api servers to be started manually.