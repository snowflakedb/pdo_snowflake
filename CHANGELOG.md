#### For the official PDO Snowflake Release Notes please refer to https://docs.snowflake.com/en/release-notes/clients-drivers/php-pdo

# Changelog

- Next release

- v4.4.0
  - Updated the `libsnowflakeclient` to v2.13.0.
  - Added support for the `SNOWFLAKE_MIN_TLS_VERSION` and `SNOWFLAKE_TLS_CIPHERS` environment variables. They apply to the driver's HTTP connections and to the cloud storage (S3) and AWS STS connections. Invalid values cause the connection to fail with a bad connection parameters error.
    - `SNOWFLAKE_MIN_TLS_VERSION` sets the minimum TLS version. Accepted values are `1.2`, `1.3`, `TLSv1.2` and `TLSv1.3` (case-insensitive). Protocols older than TLS 1.2 cannot be enabled.
    - `SNOWFLAKE_TLS_CIPHERS` is a colon-separated allowlist of cipher suites. Names starting with `TLS_` are TLS 1.3 suites (`TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`). Other names are TLS 1.2 suites in OpenSSL format (for example `ECDHE-RSA-AES256-GCM-SHA384`, `ECDHE-ECDSA-CHACHA20-POLY1305`). Specifying suites for only one TLS generation leaves the other on its defaults. A list that leaves an enabled TLS generation with no usable suite is rejected.
  - Changed the cached credential (MFA, ID token, OAuth and DPoP token) key to a versioned format that includes the host and port, the username and, for OAuth and DPoP, the IdP URL and role. This fixes cache collisions between accounts, roles or ports that shared a key.
    - Tokens cached by earlier versions are not reused, so users have to re-authenticate once after upgrading.
    - On Linux the file credential cache is now named `credential_cache_v2.json`. The name can be overridden with the `SF_TEMPORARY_CREDENTIAL_CACHE_FILE_NAME` environment variable (a plain file name, without path separators).
  - Hardened the Linux file credential cache. The cache file is validated (regular file, owned by the current user, mode `0600`) before it is written, and symlinks or files with looser permissions are refused. Created directories use mode `0700`. A set but unusable `SF_TEMPORARY_CREDENTIAL_CACHE_DIR` now results in an error instead of falling back to `XDG_CACHE_HOME` or `HOME`.
  - Fixed issues in processes that fork after the driver is initialized (for example a PHP-FPM master process). The CRL cache cleanup thread is now started on first CRL use, and forked children no longer try to join a thread they do not own or inherit a locked cache mutex.
  - Fixed a use-after-free and a data race in the CRL verification callbacks.
  - Fixed a data race caused by the CRL cache cleanup thread reading environment variables while other threads modify them.
  - CRL cache files are now written atomically, so processes sharing the cache directory never read a partially written CRL. Stale `sf_crl_tmp_*` files older than one hour, left behind by terminated writers, are cleaned up.
  - Fixed AWS Workload Identity Federation to resolve the STS endpoint using AWS SDK partition rules, so partitions such as ISO and the European Sovereign Cloud get the correct host. An explicit `wif_host` still takes precedence. The signed `GetCallerIdentity` URL now keeps the `/` path for endpoints that have none.

- v4.3.1
  - Updated the `libsnowflakeclient` to v2.12.0.
  - Updated the bundled Mozilla CA certificate list.

- v4.3.0
  - OCSP checking is now disabled by default. Set `ocspfailopen=true` (fail-open) or `ocspfailopen=false` (fail-closed) to enable it. `disableocspchecks=false` is not an opt-in. `disableocspchecks=true` disables fail-open, including `ocspfailopen=true`. Fail-closed stays on. A later default-off connection does not overwrite a prior OCSP opt-in in the same PHP process. Fail-open does not overwrite fail-closed.
  - Updated the `libsnowflakeclient` to v2.11.1.
  - Improved external-browser callback handling by matching Origin headers to the configured Snowflake account origin, accepting same-origin POST token callbacks, and keeping the listener open for tokenless GET requests.
  - Fixed Okta SAML post-back URL decoding to size the destination to the source string and to stop when the form action markup is missing or unclosed.
  - Added a global configuration: min_tls_version (snowflakedb/pdo_snowflake#535)

- v4.2.0
  - Migrated azure sdk to Azure SDK for C++ (snowflakedb/pdo_snowflake#530)
  - Updated the `libsnowflakeclient` to v2.10.0 (snowflakedb/pdo_snowflake#530)
  - Removed `wif_audience` configuration (snowflakedb/pdo_snowflake#530)
  - Added a connection parameter: workload_identity_aws_use_outbound_token (snowflakedb/pdo_snowflake#526)
  - Added a connection parameter: wif_host (snowflakedb/pdo_snowflake#524)

- v4.1.0
  - Fixed a use-after-free in the named-parameter store on parameter rebind/teardown. (SNOW-3649747)
  - `PDO::quote()` now raises IM001 (driver does not support quoting).
  - Updated the `libsnowflakeclient` to v2.9.2 (snowflakedb/pdo_snowflake#521)
  - Added a connection parameter: wif_audience (snowflakedb/pdo_snowflake#523)

- v4.0.0
  - Added support for PHP 8.5 and drop support for PHP 8.1 (snowflakedb/pdo_snowflake#501)
  - Fixed misleading error message when building the driver on Windows. (snowflakedb/pdo_snowflake#507)
  - Updated the `libsnowflakeclient` to v2.9.1 (snowflakedb/pdo_snowflake#511)
  - Added support for the toml file connection. (snowflakedb/pdo_snowflake#510)

- v3.7.0
  - Updated the `libsnowflakeclient` to v2.8.0 (snowflakedb/pdo_snowflake#503)
  - Updated the `openssl` to v3.0.19 (snowflakedb/pdo_snowflake#503)
  - Updated the `libcurl` to v8.19.0 (snowflakedb/pdo_snowflake#503)
  - Add `crl_download_max_size` parameter that provides the control of the maximum size of the CRL (snowflakedb/pdo_snowflake#495)
  - Added the "log_query_text" and "log_query_parameters" and masking sql logging and parameter loggings. (snowflakedb/pdo_snowflake#494)

- v3.6.0
  - Updated the `libsnowflakeclient` to v2.7.1 (snowflakedb/pdo_snowflake#489)
  - Updated the `openssl` to v3.0.19 (snowflakedb/pdo_snowflake#489)
  - Added support for workload identity federation authentication (snowflakedb/pdo_snowflake#463)
  - Added support for WIF impersonation via `workload_identity_impersonation_path` connection parameter (snowflakedb/pdo_snowflake#456)
  - Added support for multistatement queries (snowflakedb/pdo_snowflake#484)
  
- v3.5.0
  - Added support for `client_request_mfa_token` connection option to enable MFA token caching for username/password MFA authentication. (snowflakedb/pdo_snowflake#479)
  - Added support for `multiple statement query`. (snowflakedb/pdo_snowflake#484)
  - Deprecate CentOS 7 builds. Rocky 8/RHEL8 is now the minimum system version. (snowflakedb/pdo_snowflake#482)
  - Updated `libsnowflakeclient` to v2.7.0 (snowflakedb/pdo_snowflake#482)
  - Updated `openssl` to v3.0.18 (snowflakedb/pdo_snowflake#482)
  - Updated `libcurl` to v8.16.0 (snowflakedb/pdo_snowflake#482)
  - Add an auto-detected application path to the CLIENT_ENVIRONMENT (snowflakedb/pdo_snowflake#479)

- v3.4.0
  - Added native okta authentication support (snowflakedb/pdo_snowflake#439).
  - Fixed aarch64 build (snowflakedb/pdo_snowflake#450).
  - Removed the ARM note from the readme (snowflakedb/pdo_snowflake#447).
  - Updated the `libsnowflakeclient` to v2.6.0 (snowflakedb/pdo_snowflake#472)
  - Removed PHP version prefix from the reported PDO version (snowflakedb/pdo_snowflake#454)
  - Added support for CRL (certificate revocation list) (snowflakedb/pdo_snowflake#457).
  - Added the changelog.yml GitHub workflow to ensure changelog is updated on release PRs (snowflakedb/pdo_snowflake#459).
  - Support Decfloat type (snowflakedb/pdo_snowflake#466).
  - Added OAuth 2.0 authentication support both authorization code and client credentials (snowflakedb/pdo_snowflake#471).
