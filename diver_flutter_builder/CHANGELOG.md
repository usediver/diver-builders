## 0.2.0

- Initial public release.
- Uploads go to `https://api.usediver.com` at
  `/organizations/{org}/apps/{app}/import`, authenticated with
  `DIVER_API_KEY`. `DIVER_API_URL` points them at another API, such as
  `https://api-dev.usediver.com`.
- Enum query parameters list the values each one can take.
- `build_runner` builder aggregating `go_router` (`@TypedGoRoute`) and
  `auto_route` (`@AutoRouterConfig` / `@RoutePage`) routes into
  `diver/app_urls.json`.
- `upload_urls` executable that POSTs the generated JSON to the Diver API.
- Routes requiring a non-URL runtime object are recorded in
  `diver/app_urls_errors.json` instead of failing the build.
