# Changelog

## 0.2.0

- Initial public release.
- Uploads go to `https://api.usediver.com` at
  `/organizations/{org}/apps/{app}/import`, authenticated with
  `DIVER_API_KEY`. `DIVER_API_URL` points them at another API, such as
  `https://api-dev.usediver.com`.
- Enum query parameters list the values each one can take.
- CLI that aggregates Expo Router routes into `diver/app_urls.json`.
- `defineDiverRoute` metadata helper exported from the `./route` subpath.
- `upload` command that POSTs the generated JSON to the Diver API.
