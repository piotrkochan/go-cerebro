# Cerebro Releases

## v0.15.2

### Security
- Updated the transitive `cross-spawn` development dependency to 7.1.2 to fix command and argument injection vulnerabilities on Windows.

## v0.15.1


## v0.15.0

### Features
- Added `rbac.hide_forbidden_hosts`. When enabled, the cluster selection page lists only clusters whose overview the user can read. The option is off by default ([#124](https://github.com/piotrkochan/go-cerebro/pull/124)).

### Security
- Fixed a proxy authentication bypass by checking proxy trust against the TCP peer address. The same check protects forwarded hosts and schemes used for redirects and CSRF. Trusted proxies can now forward the client's IP in `X-Forwarded-For` without breaking proxy authentication ([#125](https://github.com/piotrkochan/go-cerebro/pull/125)).
- Request and auth audit logs now record the peer address in `remote_addr` and the client IP in `client_ip`. Cerebro uses `X-Forwarded-For` for `client_ip` only through `server.trusted_proxies`.

## v0.14.0

### Fixes
- Restored release provenance generation by using the SLSA generator's required version tag.
- Fixed frontend asset loading under a configured base path and redirected the bare base path to its trailing-slash URL while preserving query parameters ([#109](https://github.com/piotrkochan/go-cerebro/pull/109), thanks to @vCra).

### Security
- Fixed session, CSRF, and RBAC checks being bypassed for API requests under a configured base path ([#109](https://github.com/piotrkochan/go-cerebro/pull/109)).
- Pinned CI and release workflow actions, Docker base images, and the development image tool to immutable revisions.

### Development
- Updated the Go toolchain and build/development Docker images from Go 1.27.1 to 1.27.4.
- Added `make bumpgo` to select a newer Go release and update the pinned Go images and module toolchain together.

## v0.13.0

### Authentication
- Added ordered LDAP server failover with `auth.ldap.urls`, while preserving `auth.ldap.url` and named provider configuration.
- Added `auth.ldap.dial_timeout_seconds` (default 5 seconds) and `auth.ldap.read_timeout_seconds` (default 30 seconds). Failover occurs on connection or TLS errors, without retrying rejected credentials across the URL list.
- Added opt-in LDAP StartTLS on port 389 with certificate validation before binding, including failover across `urls`.

### Security
- Rejected proxy username header names associated with credentials to prevent common configuration mistakes, while keeping usernames in authentication audit logs. This name-based check does not inspect header values.

## v0.12.0

### Features
- feat: expand ilm policy wizard (#72)

### Security
- Updated js-yaml to 4.3.2 (#80).
- Replaced bcrypt with PBKDF2 for Basic Auth (#79).

## v0.11.2

### Frontend
- Constrained the cluster health dropdown to the viewport with a compact scrollbar.

### Development
- Upgraded frontend type checking to TypeScript 7.

## v0.11.1 - August 19th, 2026

- Dependency update

## v0.11.0 - July 24th, 2026

### Breaking Changes
- Replaced the old `auth.type` + `auth.settings` configuration format with provider-specific sections: `auth.basic`, `auth.ldap`, `auth.proxy`, `auth.entra_id` and `auth.oauth`.
- Basic auth users now live under `auth.basic.users`; LDAP settings now live under `auth.ldap`; trusted proxy, Microsoft Entra ID and generic OAuth/OIDC are separate provider sections.

### Security
- Added configurable YAML RBAC policies backed by Casbin for backend API authorization.
- Added per-cluster RBAC objects and feature-oriented permissions for Cerebro actions.
- Added profile page visibility for authenticated user, groups, roles and effective permissions.
- Added multi-user basic authentication with backend-only password storage.
- Added bcrypt password hashing for basic authentication checks.
- Added session max lifetime, idle timeout and cookie max-age controls.
- Added LDAP group discovery for RBAC bindings and LDAPS e2e coverage.
- Added trusted proxy authentication for oauth2-proxy and similar reverse proxies.
- Added generic OAuth/OIDC authentication provider support.
- Added direct Microsoft Entra ID authentication through OIDC authorization-code flow.
- Reworked authentication config into independent `auth.basic`, `auth.ldap`, `auth.proxy`, `auth.entra_id` and `auth.oauth` provider sections.
- Added short-form single auth providers and named provider maps.
- Added support for multiple named auth providers with globally unique provider IDs.
- Returned both auth provider type and provider ID in auth status/profile responses.
- Added OpenSSF Scorecard analysis with published reports and Code Scanning integration.

### Frontend
- Added an overview filter for hiding ILM rolled-over indices marked with `index.lifecycle.indexing_complete` [(#13)](https://github.com/piotrkochan/go-cerebro/issues/13).
- Added login buttons for configured external auth providers.
- Added user menu in the navbar with profile and logout actions.
- Fixed frontend API client session-cookie handling for Vite and generated-client requests.
- Cleared frontend auth/session stores on login and logout transitions.

### Development
- Enabled dev RBAC - `admin` has full access and `user` has read-only access.
- docker-compose oauth2-proxy development setup
- Updated the Go toolchain, CI and build images to Go 1.26.5.

### Documentation
- Added dedicated RBAC documentation and updated authentication examples to the provider-based config format.
- Added dedicated authentication docs for basic auth, LDAP, trusted proxy, Microsoft Entra ID and generic OAuth/OIDC.
- Added short example READMEs for auth-related example configs.

## v0.10.1 - July 4th, 2026

### Fixes
- Fixed ad hoc Elasticsearch URLs so `/clusters/{cluster}` API routes work after connecting with a manually entered node address.

## v0.10.0 - June 24th, 2026

This is the first Go Cerebro release. It is a fork of [lmenezes/cerebro](https://github.com/lmenezes/cerebro), rewritten from the original Java + Angular application to Go + Huma + React + TypeScript.

### Rewrite
- Replaced the Java/Play backend with a Go backend.
- Replaced the Angular frontend with a modern React + TypeScript frontend.
- Added Huma-based HTTP API registration and OpenAPI generation.
- Added generated TypeScript API client from `openapi/cerebro.json`.
- Added TanStack Router for frontend routing.
- Added TanStack Form and TanStack Store where form/app state is needed.
- Reworked frontend styling away from Bootstrap/Angular-era assets while preserving the original Cerebro layout and behavior.
- Replaced Font Awesome usage with modern React icons.
- Removed committed generated frontend bundles from the repository workflow.

### Elasticsearch
- Replaced ad hoc Elasticsearch HTTP usage with the official Go Elasticsearch client transport.
- Updated the Elasticsearch Go client to v9 and routed low-level requests through the official transport interface.
- Moved stable Elasticsearch operations to official `esapi` request builders while keeping raw REST-console requests dynamic.
- Added configurable Elasticsearch TLS trust with `es.ca_cert_file`.
- Added configurable Elasticsearch mutual TLS with `es.client_cert_file` and `es.client_key_file`.
- Added optional AWS SigV4 request signing for Amazon OpenSearch Service.
- Added validation that Elasticsearch client cert/key are configured together.
- Added response size limits for Elasticsearch responses.
- Kept ad hoc Elasticsearch hosts disabled by default through `es.allow_ad_hoc_hosts: false`.
- Added a two-node Elasticsearch development cluster in Docker Compose.
- Added development sample indices workflow support.

### API
- Added schema-aware API responses exposed through Huma/OpenAPI.
- Added OpenAPI generation command: `cerebro openapi`.
- Added generated frontend client workflow: `npm run api:generate`.
- Added OpenAPI/client consistency checks in CI.
- Added `$schema` metadata to API response models where applicable.
- Added typed endpoints for overview, nodes, aliases, templates, snapshots, repositories, REST, cat APIs, analysis, index settings, cluster settings and data explorer.
- Moved Elasticsearch-operating API routes under a global `/clusters/{cluster}` Huma route group.
- Added backend-generated cluster slugs for configured Elasticsearch hosts, including stable duplicate suffixes.
- Resolved Elasticsearch cluster targets once per request through group middleware instead of passing host data through endpoint bodies.
- Added REST-style detail endpoints for templates so list pages can load lightweight summaries first and fetch full definitions only when editing.
- Added `/auth/status` for frontend auth/session state without exposing Elasticsearch credentials.

### Frontend
- Added Vite development setup with live reload on port `5173`.
- Added Vite proxy support for the `/clusters` API prefix used by the generated client.
- Added build-time version injection and `cerebro version`.
- Added updated connect screen logo with Go mark.
- Added Cerebro favicon links and `/favicon.ico` fallback for development and embedded builds.
- Added refresh interval persistence in local storage.
- Added stable cluster loading when opening a non-overview route directly.
- Fixed header/menu regressions after the React rewrite.
- Fixed dropdown behavior for index menus and top navigation.
- Fixed notification rendering and modal z-index issues.
- Standardized modals, close buttons, ESC handling and delete confirmations.
- Added JSON syntax highlighting in read-only/editing modals.
- Improved sorting for aliases and similar list pages.
- Fixed repository form error reporting and type-specific settings templates.
- Expanded cluster and index settings pages with version-aware dynamic setting suggestions.
- Added type-aware cluster and index setting controls for booleans, numbers, sizes, durations and known enum values.
- Normalized scientific-notation numeric setting values in the settings UI and fixed settings group navigation.
- Improved cluster and index settings grouping to reduce one-item groups.
- Added overview detection and subtle highlighting for data stream backing indices.
- Unified cluster and index settings layout around the same header, filter, group navigation and pending-change panels.
- Preserved the original Cerebro overview behavior more closely, including shard controls, affected-index filtering and relocation flow.
- Unified table density, table headers and list section headers across `more` pages.
- Moved yellow/red cluster health details from the host label into a dedicated header health menu with allocation explanations and safe replica-count fixes.
- Added a shared React table component and reused it across administrative list tables for consistent headers, empty states and row details.
- Added wizard/json editing for legacy and composable index templates, including version-aware mapping field types and nested field mapping generation.
- Added component template listing, creation, editing and deletion with `composed_of` support in index templates.
- Added template type persistence in the URL and changed component-template composition to an explicit add/remove list.
- Added edited template persistence in the URL and native edit links for templates and ILM policies.
- Split component templates into user and managed tables, and removed the unused pattern column from reusable component templates.
- Split index templates into user and managed tables and added a data-stream indicator for index templates.
- Replaced text sort markers with shared up/down arrow icons across sortable tables.
- Split template loading into a lightweight list response and a separate detail request when editing one template.
- Replaced template action endpoints with REST-style `GET`, `PUT` and `DELETE /templates/{kind}/{name}` routes.
- Removed frontend handling of Elasticsearch username/password overrides; Elasticsearch credentials are resolved only by the backend host configuration.

### REST Console
- Reworked the REST page.
- Added request history handling.
- Added cURL copy support.
- Added syntax-highlighted request and response editors.
- Added resizable request/output panes with persisted split size.
- Added better handling for Elasticsearch errors so UI errors do not leak as unhandled console exceptions.
- Added cat API selection support.

### Data Explorer
- Added optional data explorer feature, disabled by default and enabled in development config.
- Added per-index browse action.
- Added table-style document browsing similar to a database client.
- Added pagination at the top and bottom.
- Added KQL-like and Lucene query modes.
- Added field/operator suggestions.
- Added insert and edit support.
- Added read-only index detection that disables write actions.
- Added document sorting, including `_id` sorting.
- Added safer modal behavior for row selection and document editing.

### Data Streams
- Added a data streams page under the `more` menu.
- Added data stream listing with status, generation, backing index count, store size, template and lifecycle details.
- Added backing index details, write-index badges and links to index settings/data explorer.
- Added data stream creation, rollover, Data Stream Lifecycle retention update and delete actions with confirmations.
- Separated ILM-managed data stream status from Data Stream Lifecycle retention editing.
- Added ILM policies page under the `more` menu with create, update, delete and JSON policy editing.
- Added wizard/json tabs for ILM policy editing, with TanStack Form-backed wizard fields for common lifecycle phases and actions.
- Split ILM policies into managed and not managed tables using Elasticsearch `in_use_by` metadata.
- Added Data Streams action for attaching an ILM policy by updating the matching composable index template, with optional backing-index update and rollover.
- Data Streams now link ILM policy details to the ILM policies page.
- Added Data Streams action for detaching ILM from the matching composable index template, with optional backing-index cleanup.
- Linked data stream ILM policy labels directly to the matching editable ILM policy form.
- Split Data Streams loading into a lightweight list endpoint and a per-stream detail endpoint selected from the URL.
- Added sortable backing-index details and non-flickering background refresh on the Data Streams page.
- Added ILM policy usage hover details showing concrete indices, data streams and templates.
- Added graceful handling for Elasticsearch versions that do not support data streams.

### Security
- Added backend REST method allowlist for proxied Elasticsearch requests.
- Added LDAP `ldaps://` requirement by default.
- Added `auth.settings.ca_cert_file` for custom LDAP CA trust.
- Added explicit `insecure_ldap` development escape hatch.
- Added first-class HTTPS listener support with `server.tls_cert_file` and `server.tls_key_file`.
- Added configurable HSTS when served through HTTPS.
- Added configurable `server.csrf_enabled` with session-bound CSRF tokens for protected API requests.
- Added frontend API interceptor support for `X-Cerebro-CSRF`.
- Protected `/clusters/{cluster}` API routes with the auth/CSRF gate.
- Changed unauthenticated API access from redirects to `401 Unauthorized`.
- Added Fetch Metadata plus same-origin `Origin`/`Referer` checks for protected API requests.
- Hardened basic-auth credential comparison with hashed constant-time comparison.
- Added `Permissions-Policy`.
- Kept CSP, referrer policy, frame and content-type protection headers.
- Added REST history body redaction for sensitive keys.
- Added tests for sensitive history redaction and truncation.
- Added gosec and govulncheck verification.
- Added frontend audit flow with `npm audit`, Retire.js and Semgrep checks.

### Configuration
- Replaced old JVM-style configuration examples with YAML config examples.
- Added `conf/application.dev.yaml` for Docker Compose development.
- Updated `conf/application.example.yaml` with current auth, Elasticsearch TLS, REST, feature flag, data and logging settings.
- Added configurable log level, log format and HTTP request log toggle.
- Added example configs for basic auth, OpenLDAP auth, OpenLDAP group auth and Elasticsearch mutual TLS.
- Updated README and CONTRIBUTING for the Go/React fork.

### CI and Release
- Added GitHub Actions CI for Go tests, frontend typechecks, OpenAPI client generation checks and builds.
- Added Docker-backed Elasticsearch compatibility e2e tests across Elasticsearch 5.x, 6.x, 7.x, 8.x and 9.x.
- Added Floci-backed AWS OpenSearch compatibility e2e tests using the normal Cerebro `hosts` and `es.aws` config path.
- Added tag-based release workflow.
- Added release package build with version linker flag.
- Added generated frontend build during release packaging.
- Added Dependabot configuration for Go modules, npm, GitHub Actions, Docker and Docker Compose.
- Added Docker image publishing to GitHub Container Registry for releases and prereleases.
- Added release notes generated from the matching manual `CHANGES.md` section with a git-cliff `Chore` section for Dependabot updates.
- Embedded frontend assets into the Go binary for releases and Docker images.
- Switched REST history storage to a pure-Go SQLite driver to support cross-platform release binaries.
- Replaced release archives with standalone binaries for Linux, macOS and Windows on common architectures.
- Added multi-architecture Docker image publishing.
- Optimized release Docker builds so frontend assets are built once on the runner architecture and reused for multi-architecture images with GitHub Actions BuildKit cache.

## v0.9.4 - April 10th, 2021

### Security updates
- Bump socket.io to 2.4.1

## v0.9.3 - December 27th, 2020

### Improvements
- Support elasticsearch 7.10 data tiers

## v0.9.2 - June 18th, 2020

### Bug fixes
- Handle node info for nodes without defined attributes Closes #448

## v0.9.1 - May 20th, 2020

### Enhancements
- Display node attributes on overview / nodes view

## v0.9.0 - April 24th, 2020

### Enhancements
- GET as default verb in the REST console #437
- Upgrade to the latest Play and other core libraries #439
- Added possibility of configuring port using CEREBRO_PORT environment var. #438
- Allow selecting kind of shard allocation in overview #423
- Sort indices on snapshot restore (5317ddd54de574708dbf02e713b5e2d0865441e0). Closes #419
- Change login user input tooltip (66b73ddd5ab818534760bc64895899825a20ec62). Closes #424
- Add content-type to copied curl command (e93ab9948c3c650a9fcdd5be2a7edbe1976cab05). Closes #426
- Include aliases in rest autocompletion (abb8ab73992dfe9708b2b34f8ba2b75924d4d7ec)
- Drop support for deprecated endpoints.
- Drop type support on rest autocomplete.

### Bug fixes
- Tolerate missing settings for repositories (2bed3327b056295b215e6a809dcbf50e8b0e7926). Closes #409
- Handle post typeless indices mappings on analysis (9dbece339a014971307506977ec71045e977d576). Closes #412

## v0.8.5 - September 18th, 2019

### Enhancements
- Update json-tree to 0.3.0 #405

### Bug fixes
- Read closed indices from routing table
- Use full setting name for index settings updates #382
- Use openjdk8 instead of oraclejdk8 for travis testing
- Update json-tree to 0.3.0 #405

## v0.8.4 - July 23rd, 2019

### Enhancements
- Support user-attr-template for LDAP auth
- Allow forwarding proxy headers to ES

## v0.8.3 - April 5th, 2019

### Enhancements
- Sbt configuration for creating rpm and deb packages #308
- Fix markdown headers of CHANGES.md #328
- Fix snapshot view for snapshot that contains `:` #351
- Update scala and main libs to the latest versions #352
- Travis CI integration #353
- Stop logging sensible data #354

### Bug fixes
- Show host in nodes overview #346

## v0.8.2 - April 2nd, 2019

### Enhancements
- Move docker file to its [own repo](https://github.com/lmenezes/cerebro-docker) #306
- Add LDAP group search #307

## v0.8.1 - June 20th, 2018

### Enhancements
- Fix markdown headers of CHANGES.md #240
- Add username formatting option to support OpenLDAP and others #246
- Simplify dockerfile #301

### Bug Fixes
- Remove firefox specific rules incompatible with firefox Quantum #235

## v0.8.0 - June 20th, 2018

### New features
- cluster status text added to navbar and tab title
- available cluster/index settings now read from ES
- added dockerfile and published to dockerhub

## v0.7.3 - April 14th, 2018

### New features
- allow saving cluster settings as persistent/transient

### Bug fixes
- fix index and repo sorting in snapshot module #236
- fixes missing initializing shard when relocating shard #250
- fix restoring snapshots with dots on name #254
- ignore_unavailable indices for overview stats #247

## v0.7.2 - November 28th, 2017

### Bug fixes
- fixes unhealty indices filter
- analyse module to work with ES 6.X

## v0.7.1 - October 17th, 2017

### Bug fixes
- fixes mass actions on selected indices
- fixes error connecting to cluster with more docs than Integer.MAX_VALUE

### Enhancements
- enabled gzip when requesting data from ES
- optimised ES response parsing
- dropped internal usage of _cat apis in favor of faster alternatives

## v0.7.0 - October 13th, 2017

### Bug fixes
- fixed rest url autocompletion
- fixed snapshot creation with selected list of indices
- fixes 'show onlly affected indices' filter

### Enhancements
- overview section optimised for big clusters
- cluster changes alerts optimised for big clusters
- gzip enabled for all api calls
- avoid piling up of slow requests

## v0.6.8 - September 30th, 2017

### Bug fixes
- fixed heading text on cat apis page
- fixed ordering for a few select components
- correctly display 0% disk usage
- fixed rendering of escaped content in rest client

### Enhancements
- add missing settings for s3 repositories
- display alias filter/routing on aliases listing
- support linux aarch64 (https://github.com/lmenezes/cerebro/issues/207)

## v0.6.7 - September 23rd, 2017

### Bug fixes
- use correct host when copying rest request for curl
- fixed restore snapshot with multiple selected indices

### Enhancements
- send content-type to ES
- hide closed indices by default on cluster overview
- display both source and target for relocating shards
- confirmation dialogs displayed over alert notifications

### New features
- support flush index from cluster overview

## v0.6.6 - July 26th, 2017

### Bug fixes
- support non valid json requests through rest client
- consistent icon for coordinating nodes

### Enhancements
- remove trailing / from ES hosts
- fix nodes tab to handle aws nodes
- order indices alphabetically on aliases page
- ensure unassigned shards ordering
- max width to alerts
- display single alias on overview
- improve performance of overview index filtering

## v0.6.5 - April 6th, 2017

### Bug fixes
- logout action to use relative path
- correctly handle an empty cat api response
- consider both string and text types on field analysis

### Enhancements
- updated known node types(included ingest, renamed client to coordinating)
- support changing refresh interval

## v0.6.4 - March 30th, 2017

### Bug fixes
- use relative path for authentication action

### Enhancements
- support indices with special characters (for ES < 2.X))

## v0.6.3 - March 22nd, 2017

### Bug fixes
- fixed node stats danger indication in overview

### Enhancements
- display all index aliases on overview
- improved error messages

## v0.6.2 - March 21st, 2017

### Bug fixes
- consider initializing/relocating/unassigned shards as unhealthy
- fixed showSpecialIndices toggle on snapshot
- recognise roles set with yes/no

### Enhancements
- moved internal play settings from config file
- overview tooltips on node stats
- do not require user-domain on LDAP login
- shorter classpath for init script

### New features
- support for custom base path
- added index stats action to overview

## v0.6.1 - March 10th, 2017

### Bug fixes
- correct play.i18n.langs format
- set an application.home default

## v0.6.0 - March 9th, 2017

### Enhancements
- support aws clusters
- order list of clusters alphabetically
- count primary and replicas on cluster overview
- use password input field

### New features
- support rest client history
- nodes module

## v0.5.1 - February 11th, 2017

### Enhancements
- consistent node sorting on cluster overview
- support host name on lists of known hosts

### Bug fixes
- avoid parsing errors when ES requests fail
- fixes select shard for relocation menu entry

## v0.5.0 - January 19th, 2017

### Bug fixes
- fixed stuck shard state

### New features
- added authentication support

## v0.4.2 - January 4th, 2017

### Bug fixes
- fixed issue that prevent alias removal
- only display unassigned shard count when count is > 0

### New features
- support shard relocation
- support edit index template
- added cat module

## v0.4.1 - December 6th, 2016

### Bug fixes
- fix indices selection on snapshot creation

## v0.4.0 - December 2nd, 2016

### Bug fixes
- fix favicon for
- handle cpu / load info from both 2.X and 5.X

### Enhancements
- pagination buttons unselectable
- display relocating / initializing shards on overview

### New features
- copy to curl to rest client
- repositories / snapshots module

## v0.3.1 - November 17th, 2016

### Bug fixes
- displayed node roles

## v0.3.0 - November 3rd, 2016

### Bug fixes
- rest client format body button
- only display cluster changes if cluster name hasnt changed

### Enhancements
- load default cluster settings values

### New features
- added index settings module

## v0.2.0 - August 25th, 2016

### New features
- analysis api
- index template api
- cluster settings api
- notify regarding created/deleted indices and joining/leaving nodes

## v0.1.0 - July 14th, 2016

First cerebro release.

### Features
- cluster overview
- rest client
- aliases management
- index creation
