# Changelog

## 1.3.2 (unreleased)

### Changed

- **Dropped support for PHP 8.1 and 8.2**, the minimum version is PHP 8.3. The last version supporting PHP 8.1 and 8.2
  is 1.3.1.
- Requires `nette/http` `^3.4.3`, which fixes the security issue
  [GHSA-p2hj-m785-hrx9](https://github.com/nette/http/security/advisories/GHSA-p2hj-m785-hrx9). The fix is not available
  for PHP 8.1 and 8.2.

## 1.3.0 (2026-11-07)

### Added

- **Versioning** of API clients (opt-in, section `restino.versioning`) - see [documentation](.docs/versioning.md)
  - client version from a request header or a custom `VersionResolver`, `ClientVersion` service
  - minimum version check with configurable rejection (`426` by default), `#[MinVersion]`, `#[Unversioned]`
  - advertised headers `X-Api-Min-Version` / `X-Api-Current-Version` and `Vary`
  - input adapters `#[Upgrade]`, output adapters `#[Downgrade]` on response classes and actions,
    step-by-step conversion of nested objects
  - version-based routing - `since` / `before` arguments of `#[Get]`, `#[Post]`, `#[Put]`, `#[Delete]`
  - `Inventory` for detecting dead adapters, PHPStan rule for `ClientVersion::before()` branches
    (`phpstan/extension.neon`)
- `ApiRouterFactory` service creating `ApiRouter` from controller attributes
- Filter order constraints `Configuration::after()` / `before()`, `Chain::getOrderedFilters()`, `Chain::has()`
- `Cors` option `expose_headers` and `CorsHeaderProvider` services
- `Context::getEndpoint()`
- `Serializer` registered as a service (`restino.serializer`), `AbstractResult::setSerializer()` / `getSerializer()`
- Configurable page size of collections - `restino.collection.defaultLimit` (100) and `maxLimit` (1000, `null` =
  unlimited), per result `CollectionResult::setLimits()`

### Changed

- `Dispatcher` removes filters created from attributes from the shared `Chain` after the chain is built. Previously
  they stayed registered and a second dispatch in the same process (workers, integration tests) failed with
  *Filter with name ... is already registered*.
- `SchemaGenerator` allows the same method and path for endpoints with non-overlapping version ranges.
- `Expand` serializes objects with the serializer of the result (`Expand::map()` has an optional third argument).
  The JSON output is unchanged.
- `Cors` reads `CorsHeaderProvider` services from the container.
- Tested on PHP 8.6, CI runs PHPStan and code coverage on PHP 8.6.

### Fixed

- `Configuration::only()` / `except()` with a list of actions registered only the last one.
- `Filter` with a wildcard in multiple values (`?name=a*,b`) failed with `TypeError`.
- `Chain::add()` with an invalid filter throws `InvalidArgumentException` instead of a PHP error,
  `Dispatcher` checks that the controller implements `IController`.
- Pagination headers are sent as strings.

### Development

- PHPStan 2 (level 8) without errors: fixed configuration, `make phpstan`, PHPStan job in CI.
- `nette/database` and `varhall/dbino` in `require-dev` (and `suggest`) - optional integrations are analysed and tested.
- Code coverage in CI uses Xdebug instead of phpdbg.

### Documentation

- New chapters [Responses](.docs/results.md) and [Versioning](.docs/versioning.md).
- Endpoints: input mapping rules (merged parameters, `array` parameters, missing values, defaults of action
  parameters), all validation attributes, validation error format, raw request.
- Filters: overview of bundled filters, correct `Collection` output (pagination headers), `Expand` with
  `IExpandable`, `Map` filter, security note for `Filter`, filter parameters via services, CORS preflight routing,
  filter order, working examples of `Closure` and custom filters.
- Fixed examples (namespaces, imports, missing quotes, removing filters, route parameters, `Rule` arguments).
