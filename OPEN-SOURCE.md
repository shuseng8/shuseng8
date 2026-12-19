# Open source

Contributions to other people's projects, grouped by status. Status comes from GitHub and is updated when a PR changes state. An open PR is not an accepted one.

Last updated: 2026-12-20

**23 merged, 6 open, 5 closed.**

## Merged

| Project | PR | What it does |
| --- | --- | --- |
| Jenkins Batch Control | [#192](https://github.com/jenkinsci/batch-control-plugin/pull/192) | Makes the JenkinsRule tests wait until the page's background JavaScript has finished before reading the Request Run form, fixing flaky HtmlUnit XPath failures (fix for [#189](https://github.com/jenkinsci/batch-control-plugin/issues/189)). Merged Dec 14, 2026 by YongGoose. |
| Spring LDAP | [#1951](https://github.com/spring-projects/spring-ldap/pull/1951) | Deprecates the DIGEST-MD5 authentication strategy, citing RFC 6331, and points to simple bind over TLS as the replacement. Merged Dec 12, 2026 by jzheaux. |
| Rockcraft | [#1469](https://github.com/canonical/rockcraft/pull/1469) | Clarifies how to exit the Multipass VM in the 12-factor tutorials (fix for [#1467](https://github.com/canonical/rockcraft/issues/1467)). Merged Dec 8, 2026. |
| Rockcraft | [#1475](https://github.com/canonical/rockcraft/pull/1475) | Adds complete `rockcraft.yaml` examples, included from the profile templates, to the six 12-factor extension reference pages (fix for [#1464](https://github.com/canonical/rockcraft/issues/1464)). Merged Dec 8, 2026. |
| Argo Rollouts Datadog plugin | [#26](https://github.com/argoproj-labs/rollouts-plugin-metric-datadog/pull/26) | Adds a `gate` source that runs a Datadog Deployment Gate evaluation as an analysis measurement (fix for [#24](https://github.com/argoproj-labs/rollouts-plugin-metric-datadog/issues/24)). Merged Dec 8, 2026; mubarak-j says it ships in v0.3.0. |
| Rockcraft | [#1470](https://github.com/canonical/rockcraft/pull/1470) | Moves the Included or excluded files section so it sits directly after Project requirements on the 12-factor extension reference pages (fix for [#1465](https://github.com/canonical/rockcraft/issues/1465)). Merged Dec 2, 2026. |
| NVIDIA cuDF Spark | [#17183](https://github.com/NVIDIA/cudf-spark/pull/17183) | Records the first release of 11 configs whose Since Version said Unreleased (fix for [#17149](https://github.com/NVIDIA/cudf-spark/issues/17149)). Merged Dec 2, 2026. |
| NVIDIA CUDA-Q Pulse | [#410](https://github.com/NVIDIA/cudaq-pulse/pull/410) | Refuses a float, bool or string for `levels` in `simulate()` instead of truncating it with `int()` (fix for [#367](https://github.com/NVIDIA/cudaq-pulse/issues/367)). Merged Nov 30, 2026. |
| NVIDIA aicr | [#4052](https://github.com/NVIDIA/aicr/pull/4052) | Pins the argocd, flux, and argocd-helm bundler READMEs with golden files (fix for [#4039](https://github.com/NVIDIA/aicr/issues/4039)). Merged Nov 30, 2026. |
| NVIDIA CUDA-Q Pulse | [#409](https://github.com/NVIDIA/cudaq-pulse/pull/409) | Checks the name and the factory given to `register_quantum_system` and raises `InvalidTypeError` at registration (fix for [#392](https://github.com/NVIDIA/cudaq-pulse/issues/392)). Merged Nov 30, 2026. |
| NVIDIA aicr | [#4061](https://github.com/NVIDIA/aicr/pull/4061) | Fills Source cells for six manifest-only components and rewords the README so catalog and recipe provenance is stated precisely (fix for [#4040](https://github.com/NVIDIA/aicr/issues/4040)). Merged Nov 30, 2026. |
| OpenSearch SQL | [#5993](https://github.com/opensearch-project/sql/pull/5993) | Supports casting boolean to double and float in the Calcite engine (fix for [#5987](https://github.com/opensearch-project/sql/issues/5987)). Merged Nov 30, 2026. |
| OpenSearch SQL | [#5992](https://github.com/opensearch-project/sql/pull/5992) | Returns HTTP 400 for an empty cursor on `_plugins/_sql` and `_plugins/_sql/close` (fix for [#5983](https://github.com/opensearch-project/sql/issues/5983)). Merged Nov 30, 2026. |
| OpenSearch SQL | [#5955](https://github.com/opensearch-project/sql/pull/5955) | Accepts a single value in `mvindex` and date/time values in `split`. Merged Nov 30, 2026. |
| pgAdmin | [#10881](https://github.com/pgadmin-org/pgadmin4/pull/10881) | Adds Query Tool autocomplete tests for reusing results when there is text after the cursor (follow-up for [#10819](https://github.com/pgadmin-org/pgadmin4/issues/10819)). Merged Nov 27, 2026. |
| pgAdmin | [#10835](https://github.com/pgadmin-org/pgadmin4/pull/10835) | Remembers the last used folder per purpose in Desktop file dialogs. Merged Nov 27, 2026. |
| MAAS Terraform Modules | [#132](https://github.com/canonical/maas-terraform-modules/pull/132) | Updates the Testflinger action and turns on its built-in retries for flaky bare-metal test runs. Merged Nov 26, 2026. |
| Keycloak | [#55210](https://github.com/keycloak/keycloak/pull/55210) | Records the ID of a new organization group in its create admin event path, so the event can be found under the group. Merged Nov 26, 2026. |
| Terraform AWS Provider | [#51220](https://github.com/hashicorp/terraform-provider-aws/pull/51220) | Adds the T8i and T9g instance types to the burstable instance family lists in the EC2 and ECS documentation. Merged Nov 24, 2026. |
| Spring WS | [#1990](https://github.com/spring-projects/spring-ws/pull/1990) | Excludes web fonts from the published javadoc jars, shrinking the spring-xml javadoc jar from 4.2 MB to 291 KB. Merged Nov 23, 2026. |
| OpenSearch Migrations | [#3535](https://github.com/opensearch-project/opensearch-migrations/pull/3535) | Stops using the GNU-only `tac` command to order CloudFormation events in `aws-bootstrap.sh`. Merged Nov 17, 2026. |
| Kestra | [#22414](https://github.com/kestra-io/kestra/pull/22414) | Shows Started filter dates in the Settings timezone instead of the browser timezone. Merged Nov 9, 2026. |
| Kestra | [#22395](https://github.com/kestra-io/kestra/pull/22395) | Adds a unit test for the NamespaceFilesEmpty empty state. Merged Nov 9, 2026. |

## Open

| Project | PR | What it does | State |
| --- | --- | --- | --- |
| Keycloak | [#54849](https://github.com/keycloak/keycloak/pull/54849) | Rejects empty or blank credential labels in the Account API and in the OTP and Passkey setup flows. | Rebased onto latest main again (Dec 8) to resolve an upgrade-notes conflict; tests pass. One unrelated flaky Base IT test failed in CI; a re-run was asked for (Dec 9). Approved by vaceksimon; waiting for a code-owners review. |
| OpenSearch Neural Search | [#2100](https://github.com/opensearch-project/neural-search/pull/2100) | Reports `hits.total` relation as `gte` only when the hybrid query hit count exceeds `track_total_hits`, matching Lucene's threshold. | vibrantvarun confirmed the fix (Dec 2) and asked for boundary tests; tests added and rebased (Dec 3). Asked for a re-run of a flaky Multi-Node Integ Test (Dec 5). martin-gaievski reviewed (Dec 7) and asked for a follow-up issue about a pre-existing collapse-collector problem; opened as [#2122](https://github.com/opensearch-project/neural-search/issues/2122) (Dec 9). martin-gaievski asked for more boundary tests and a CHANGELOG link fix (Dec 9); added and pushed, rebased onto main (Dec 11). Waiting for re-review. |
| Spring Cloud AWS | [#1734](https://github.com/awspring/spring-cloud-aws/pull/1734) | Clarifies that the Kinesis binder's `shardIteratorType` applies only when a shard has no stored checkpoint, and that setting `TRIM_HORIZON` does not reset existing checkpoints. | Rebased onto main after [#1685](https://github.com/awspring/spring-cloud-aws/pull/1685) merged (Nov 29). Ready for the release. |
| Argo CD | [#31139](https://github.com/argoproj/argo-cd/pull/31139) | Automatically collapses the application status panel on short windows so more of the tree, network, or list view stays visible. | Rebased onto the latest master on Dec 17 after a merge conflict, resolving an import conflict; CI passed. CodeRabbit comments addressed, waiting for review. |
| pgJDBC | [#4548](https://github.com/pgjdbc/pgjdbc/pull/4548) | Makes `BlobInputStream` read from its own position after a cancelled read, skip or reset and a rollback to savepoint (fix for [#4541](https://github.com/pgjdbc/pgjdbc/issues/4541)). | vlsi requested changes (Nov 30); addressed. vlsi approved (Dec 13) with minor findings, which were addressed on Dec 14. Waiting for a maintainer to merge. |
| OpenSearch Migrations | [#3646](https://github.com/opensearch-project/opensearch-migrations/pull/3646) | Exposes the Traffic Replayer request filter as `requestFilterConfig` under `replayerConfig` in the workflow config, and skips requests that SigV4 cannot sign (no Host header, or an unsupported HTTP method) by default on SigV4 targets, recording the skip reason on the tuple (fix for [#3632](https://github.com/opensearch-project/opensearch-migrations/issues/3632)). | Opened Dec 15, 2026; assigned by jzonthemtn. jzonthemtn merged main into the branch on Dec 19; CI passed on that commit (77 checks, none failing). jzonthemtn thanked us for the PR (Dec 16). Waiting for review. |

## Closed

| Project | PR | What it does | State |
| --- | --- | --- | --- |
| Canonical Craft Application | [#1291](https://github.com/canonical/craft-application/pull/1291) | Would have made the `CRAFT_BUILD_ON` spread test check that the build really ran on armhf, not just the artifact name (fix for [#1277](https://github.com/canonical/craft-application/issues/1277)). | Closed by us (Dec 15, 2026) after tigarmo's review: the test cannot run until the testcraft snap is published and tested nightly. |
| Apache Maven Release | [#1548](https://github.com/apache/maven-release/pull/1548) | Would have moved off the MavenProject and artifact APIs deprecated since Maven 3 (fix for [#1547](https://github.com/apache/maven-release/issues/1547)). | Closed by author (Dec 6, 2026): not continuing. |
| Canonical Tenant Service | [#221](https://github.com/canonical/tenant-service/pull/221) | Would have added an AGENTS.md with the repository architecture and coding guidelines (fix for [#217](https://github.com/canonical/tenant-service/issues/217)). | Closed by nsklikas on Dec 1, 2026: AGENTS.md is a sensitive file they want the team to implement internally; please wait for confirmation on the issue before starting work. |
| Grafana Beyla | [#3343](https://github.com/grafana/beyla/pull/3343) | Would have added one page for the Linux package install modes and the Alloy-first startup order, linked from the installer prompts (fix for [#3333](https://github.com/grafana/beyla/issues/3333)). | Closed by marctc on Nov 30, 2026: please get the issue assigned first, sign the CLA and commits, and keep PR descriptions shorter. |
| Spring Cloud AWS | [#1730](https://github.com/awspring/spring-cloud-aws/pull/1730) | Would have managed the `aws-crt` version alongside the AWS SDK version in the bill of materials. | Closed by MatejNedic on Nov 29, 2026: depend on `aws-crt-client` instead, so the CRT version follows the SDK BOM automatically. |
