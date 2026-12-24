<p align="center">
  <img width="280" alt="Art Loop GIF by Pi-Slices" src="https://github.com/user-attachments/assets/59dbdf7f-0b5d-49d0-a7d6-7fb4aafeb78a"/>
</p>

<h1 align="center">Shubham Sen Gupta</h1>

<p align="center">
  Backend and cloud engineer in Bengaluru.<br/>
  Java, Spring Boot, AWS, and the occasional frontend.
</p>

<p align="center">
  <a href="https://github.com/shuseng8">GitHub</a> ·
  <a href="https://www.linkedin.com/in/shuseng8/">LinkedIn</a> ·
  <a href="https://x.com/shuseng8">X</a> ·
  <a href="https://shubhamsengupta.substack.com/">Substack</a>
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img alt="Kafka" src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white"/>
  <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white"/>
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D"/>
  <img alt="Snowflake" src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white"/>
</p>

---

## Stack

| | |
|---|---|
| **Backend** | Java, Java 25, Spring Boot, Spring Cloud, microservices, REST APIs, JUnit |
| **Cloud & DevOps** | AWS, Terraform, CloudFormation, Kubernetes, Jenkins, GitHub Actions, Splunk, OpenTelemetry |
| **Data** | Kafka, Airflow, Snowflake, Python, GenAI |
| **Frontend** | JavaScript, TypeScript, React, Vue.js |
| **Open source** | OpenSearch, Keycloak, Spring Cloud AWS, Kestra |

## Orgs Worked With

Tata Consultancy Services · TransUnion · Accenture · Cognizant

## Open source

Contributing since December 2020. Backend work, bug fixes, features, and cleanup. Day-to-day stack on that work: Java, Spring Boot, REST APIs, JavaScript, TypeScript, React, and Git.

Maintained [Surveillance Bomb Diffusion Robot](https://github.com/ssg8288/Surviellance-Bomb-Diffusion-Robot) during DevScript Winter of Code 2020. A copy also sits at [shuseng8/Surviellance-Bomb-Diffusion-Robot](https://github.com/shuseng8/Surviellance-Bomb-Diffusion-Robot).

23 merged PRs, 6 open ones, and 5 closed in other people's projects. Open does not mean accepted. The full list with links and current status is in [OPEN-SOURCE.md](./OPEN-SOURCE.md).

- **[Keycloak](https://github.com/keycloak/keycloak/pull/54849)** — [rejects empty credential labels](https://github.com/keycloak/keycloak/pull/54849) in the Account API and setup flows (open; rebased onto latest main on Dec 22, CI passing, approved by vaceksimon, waiting for a code-owners review), and [records the ID of a new organization group](https://github.com/keycloak/keycloak/pull/55210) in its create admin event (merged).
- **[OpenSearch](https://github.com/opensearch-project/opensearch-migrations/pull/3535)** — [stopped using `tac` to order CloudFormation events](https://github.com/opensearch-project/opensearch-migrations/pull/3535) in the migrations bootstrap script (merged). Also merged: [accepting single values in `mvindex` and date/time values in `split`](https://github.com/opensearch-project/sql/pull/5955), [returning HTTP 400 for an empty SQL cursor](https://github.com/opensearch-project/sql/pull/5992), and [casting boolean to double and float in the Calcite engine](https://github.com/opensearch-project/sql/pull/5993). Open work includes [fixing the hybrid query `hits.total` relation](https://github.com/opensearch-project/neural-search/pull/2100) (open; boundary tests added Dec 3, asked for a re-run of a flaky Multi-Node Integ Test on Dec 5, reviewed by martin-gaievski on Dec 7 and Dec 9, extra boundary tests added on Dec 11, review comments from Dec 21 and Dec 22 addressed and rebased on Dec 24, waiting for re-review). Open: [exposing the replayer request filter in the workflow config and skipping requests SigV4 can't sign by default](https://github.com/opensearch-project/opensearch-migrations/pull/3646), assigned by a maintainer, waiting for review.
- **[Spring Cloud AWS](https://github.com/awspring/spring-cloud-aws/pull/1734)** — [clarifies Kinesis binder `shardIteratorType` documentation](https://github.com/awspring/spring-cloud-aws/pull/1734) (open; rebased onto main after the Kinesis integration merged). A PR to [manage the `aws-crt` version with the AWS SDK version](https://github.com/awspring/spring-cloud-aws/pull/1730) was closed; the maintainers prefer depending on `aws-crt-client` so the CRT version follows the SDK BOM.
- **[Spring](https://github.com/spring-projects/spring-ws/pull/1990)** — [excluded fonts from javadoc jars](https://github.com/spring-projects/spring-ws/pull/1990) in Spring WS (merged), and [deprecated the DIGEST-MD5 authentication strategy](https://github.com/spring-projects/spring-ldap/pull/1951) in Spring LDAP (merged on Dec 12).
- **[Kestra](https://github.com/kestra-io/kestra/pull/22414)** — [showed Started filter dates in the Settings timezone](https://github.com/kestra-io/kestra/pull/22414), and [added a unit test for NamespaceFilesEmpty](https://github.com/kestra-io/kestra/pull/22395). Both merged.
- **[Argo CD](https://github.com/argoproj/argo-cd/pull/31139)** — [compacts the application header on short windows](https://github.com/argoproj/argo-cd/pull/31139). Open; rebased onto the latest master on Dec 17 after a merge conflict, CI passed, waiting for review.
- **[Terraform AWS Provider](https://github.com/hashicorp/terraform-provider-aws/pull/51220)** — [added T8i and T9g to the burstable instance family lists](https://github.com/hashicorp/terraform-provider-aws/pull/51220). Merged.
- **[MAAS Terraform Modules](https://github.com/canonical/maas-terraform-modules/pull/132)** — [turns on Testflinger action retries](https://github.com/canonical/maas-terraform-modules/pull/132) for flaky bare-metal CI. Merged.
- **[NVIDIA AICR](https://github.com/NVIDIA/aicr/pull/4052)** — [pins the argocd, flux, and argocd-helm bundler READMEs with golden files](https://github.com/NVIDIA/aicr/pull/4052), and [states catalog and recipe provenance precisely](https://github.com/NVIDIA/aicr/pull/4061). Both merged.
- **[pgAdmin](https://github.com/pgadmin-org/pgadmin4/pull/10835)** — [remembers the last used folder per purpose](https://github.com/pgadmin-org/pgadmin4/pull/10835) in Desktop file dialogs, and [added autocomplete tests for text after the cursor](https://github.com/pgadmin-org/pgadmin4/pull/10881) in the Query Tool. Both merged.
- **[Rockcraft](https://github.com/canonical/rockcraft/pull/1469)** — [clarifies how to exit the Multipass VM](https://github.com/canonical/rockcraft/pull/1469) in the 12-factor tutorials (merged on Dec 8), [moves the Included or excluded files section higher](https://github.com/canonical/rockcraft/pull/1470) in the 12-factor extension refs (merged), and [adds complete `rockcraft.yaml` examples](https://github.com/canonical/rockcraft/pull/1475) to them (merged on Dec 8).
- **[Jenkins Batch Control](https://github.com/jenkinsci/batch-control-plugin/pull/192)** — [makes the JenkinsRule tests wait for the page's background JavaScript](https://github.com/jenkinsci/batch-control-plugin/pull/192) before reading the Request Run form, fixing flaky HtmlUnit XPath failures. Merged by YongGoose on Dec 14.
- **[Canonical](https://github.com/canonical/craft-application/pull/1291)** — a PR to [make the `CRAFT_BUILD_ON` spread test check the build architecture](https://github.com/canonical/craft-application/pull/1291) in Craft Application, closed by us on Dec 15 after tigarmo's review (the test cannot run until the testcraft snap is published and tested nightly), and a PR to [add an AGENTS.md](https://github.com/canonical/tenant-service/pull/221) to Tenant Service, which was closed by nsklikas on Dec 1 because they want the team to implement that file internally.
- **[Grafana Beyla](https://github.com/grafana/beyla/pull/3343)** — [adds one page for the Linux install modes and startup order](https://github.com/grafana/beyla/pull/3343). Closed by marctc on Nov 30: please get the issue assigned first, sign the CLA and commits, and keep PR descriptions shorter.
- **[NVIDIA CUDA-Q Pulse](https://github.com/NVIDIA/cudaq-pulse/pull/409)** — [checks `register_quantum_system` arguments](https://github.com/NVIDIA/cudaq-pulse/pull/409) and [refuses non-integer `levels` in `simulate()`](https://github.com/NVIDIA/cudaq-pulse/pull/410). Both merged.
- **[NVIDIA cuDF Spark](https://github.com/NVIDIA/cudf-spark/pull/17183)** — [records the first release of 11 configs marked Unreleased](https://github.com/NVIDIA/cudf-spark/pull/17183). Merged.
- **[Apache Maven Release](https://github.com/apache/maven-release/pull/1548)** — [moves off the Maven API deprecated since Maven 3](https://github.com/apache/maven-release/pull/1548). Closed by author on Dec 6, 2026: not continuing.
- **[pgJDBC](https://github.com/pgjdbc/pgjdbc/pull/4548)** — [keeps `BlobInputStream` reading from its own position after a failed call](https://github.com/pgjdbc/pgjdbc/pull/4548) and a rollback to savepoint. Open; approved by vlsi on Dec 13, his minor findings addressed on Dec 14, waiting for a maintainer to merge.
- **[Argo Rollouts Datadog plugin](https://github.com/argoproj-labs/rollouts-plugin-metric-datadog/pull/26)** — [adds a Datadog Deployment Gates source](https://github.com/argoproj-labs/rollouts-plugin-metric-datadog/pull/26). Merged on Dec 8, 2026; it ships in v0.3.0.

Profile: [github.com/shuseng8](https://github.com/shuseng8)
