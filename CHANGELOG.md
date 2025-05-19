# Changelog


## 2024-04-12
- Handle missing optional field in the response without raising

## 2024-04-12
- Support config reload without restart via SIGHUP or file watch

## 2024-04-15
- Fix the off-by-one error in the date range iterator

## 2024-04-15
- Bump the version and tag the release in the repo

## 2024-04-18
- Refactor config loading into a separate module for better testability

## 2024-04-21
- Clean up leftover code from the previous implementation

## 2024-04-27
- Adjust buffer size for the stream reader to reduce memory usage

## 2024-04-30
- Refactor config loading into a separate module for better testability

## 2024-05-03
- Implement fallback to default value when config key is missing

## 2024-05-06
- Correct the comparison that was using the wrong operator

## 2024-05-09
- Remove hardcoded credentials and move to env-based configuration

## 2024-05-12
- Refactor the client to use async context manager for the session

## 2024-05-18
- Adjust the threshold so we only log when it's actually an issue

## 2024-05-21
- Clean up the commented-out code that was left from debugging

## 2024-05-21
- Handle the redirect response and follow it to get the final resource

## 2024-05-24
- Add a small delay between retries to avoid thundering herd

## 2024-05-30
- Support both relative and absolute paths for the config file

## 2024-06-17
- Add validation for the config schema before applying settings

## 2024-06-20
- Refactor utils to use a single source of truth for default values

## 2024-07-11
- Fix issue where empty input was not validated before passing to the parser

## 2024-08-07
- Simplify the CLI by merging the two similar subcommands into one

## 2024-08-07
- Fix the test that was flaky due to reliance on system time

## 2024-08-13
- Clean up the deprecated alias and point callers to the new name

## 2024-08-19
- Handle timeout gracefully and return a clear error to the caller

## 2024-08-22
- Clean up the formatting and run the linter on the changed files

## 2024-08-25
- Update the API docs with the new query parameters and examples

## 2024-08-28
- Implement proper cleanup of resources when the process receives SIGTERM

## 2024-08-28
- Update the license file and add the new third-party notices

## 2024-08-31
- Correct typo in the error message shown when validation fails

## 2024-09-03
- Clean up the formatting and run the linter on the changed files

## 2024-09-06
- Simplify the main loop by extracting request handling into a dedicated function

## 2024-09-24
- Clean up duplicate logic between the sync and async code paths

## 2024-09-24
- Improve the startup time by lazy-loading the heavy modules

## 2024-09-24
- Improve the setup script to check for required tools before running

## 2024-09-24
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2024-09-27
- Update the contributing guide with the new review process

## 2024-09-27
- Handle the case when the config file exists but is not readable

## 2024-09-30
- Adjust the pool size to match the actual concurrency we need

## 2024-09-30
- Update the deployment docs with the new environment variables

## 2024-09-30
- Update documentation to reflect the new API and usage examples

## 2024-10-03
- Refactor the data layer to separate read and write paths

## 2024-10-09
- Refactor the helper to accept an optional callback for progress

## 2024-10-21
- Support optional config file path via env var for easier deployment

## 2024-10-24
- Improve the startup time by lazy-loading the heavy modules

## 2024-11-08
- Fix the memory leak in the long-running worker process

## 2024-11-08
- Bump the Docker base image to get the latest security patches

## 2024-11-08
- Fix the ordering of middleware so auth runs before the handler

## 2024-11-08
- Correct typo in the error message shown when validation fails

## 2024-11-11
- Bump the CI image to use the latest stable runner version

## 2024-11-20
- Clean up debug print statements before the release

## 2024-12-14
- Simplify the config merge logic so overrides are predictable

## 2024-12-14
- Fix the test that was flaky due to reliance on system time

## 2024-12-17
- Clean up leftover code from the previous implementation

## 2024-12-23
- Adjust buffer size for the stream reader to reduce memory usage

## 2024-12-23
- Adjust the queue size to prevent drops under burst traffic

## 2024-12-26
- Add a note in the README about the breaking change in 2.0

## 2025-01-01
- Bump dependency to get the security fix for the reported CVE

## 2025-01-10
- Update documentation to reflect the new API and usage examples

## 2025-01-16
- Support environment-specific overrides via separate config files

## 2025-01-19
- Improve performance by caching the result of the expensive lookup

## 2025-01-19
- Handle the duplicate key case by merging the values instead of failing

## 2025-01-28
- Support optional config file path via env var for easier deployment

## 2025-01-28
- Refactor the client to use async context manager for the session

## 2025-01-31
- Update the license file and add the new third-party notices

## 2025-01-31
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-02-06
- Refactor the helper to accept an optional callback for progress

## 2025-02-09
- Correct the logic that determined whether to use cache or not

## 2025-02-12
- Implement a small in-memory cache for the config to avoid re-reading

## 2025-02-18
- Clean up the commented-out code that was left from debugging

## 2025-02-21
- Handle the partial write case and retry the remaining bytes

## 2025-03-05
- Remove the temporary debug endpoint before the release

## 2025-03-08
- Update documentation to reflect the new API and usage examples

## 2025-03-14
- Fix issue where empty input was not validated before passing to the parser

## 2025-03-17
- Remove the feature flag now that the feature is fully rolled out

## 2025-03-20
- Bump the tool version and update the pre-commit hook config

## 2025-03-26
- Add integration tests for the new export endpoint

## 2025-04-10
- Refactor config loading into a separate module for better testability

## 2025-04-10
- Adjust the default concurrency limit based on load test results

## 2025-04-13
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2025-04-16
- Implement proper backoff with jitter for the retry logic

## 2025-05-01
- Remove hardcoded credentials and move to env-based configuration

## 2025-05-13
- Correct the docstring to match the actual behavior of the function

## 2025-05-19
- Add a smoke test that runs in CI to catch obvious regressions
