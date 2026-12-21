# Changelog

## 0.2.0

- Initial public release.
- Uploads go to `https://api.usediver.com` at
  `/organizations/{org}/apps/{app}/import`, authenticated with
  `DIVER_API_KEY`. `DIVER_API_URL` points them at another API, such as
  `https://api-dev.usediver.com`.
- Enum query parameters list the values each one can take.
- `@DiverRoute` annotation and KSP processor that aggregate Jetpack Navigation
  type-safe routes into `diver/app_urls.json`.
- `UrlUploaderKt` entrypoint that POSTs the generated JSON to the Diver API.
