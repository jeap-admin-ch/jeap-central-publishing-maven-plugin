# AGENTS.md

Guidance for coding agents working on this repository. To use the plugin, read [README.md](README.md) and
[docs/](docs/) instead.

`jeap-central-publishing-maven-plugin` is a fork of Sonatype's
[central-publishing-maven-plugin](https://central.sonatype.org/publish/publish-portal-maven/), used to publish
jEAP's open-source Maven artifacts to Maven Central. [docs/architecture.md](docs/architecture.md) is the
authoritative description of the fork: the upstream release it tracks, its four intentional behavior changes, the
patched upstream files, the switch from Plexus to JSR-330 and the module layout.

## Build and test

```bash
./mvnw verify                                  # full build with all tests; no Docker, no network
./mvnw -P maven-central-publish -Dgpg.skip verify  # check the publishing profile locally, uploads nothing
```

- `./mvnw` downloads Maven from an internal repository, so it only works inside the BIT network.
- Main classes are compiled for Java 11 (`maven.compiler.release`), the tests for Java 25
  (`maven.compiler.testRelease`). The sisu scanner of the Maven that *runs* the plugin has to read the class files
  (see [docs/architecture.md](docs/architecture.md#class-files-for-java-11)), so main code must stay Java 11
  compatible.
- Dependencies must still work inside Maven 3. `plexus-utils` stays on 3.x (capped in `renovate.json`), and the
  Maven 4 lines of the `maven-*` artifacts and of the plugin testing harness are off limits.
- The `run-its` and `run-publish-its` profiles cannot be used: `src/it` and its mockserver setup were not taken over
  from upstream. `PublishMojoIntegrationTest` covers the `publish` goal instead, against the local stand-in
  `StubPortal`.

## Working with the fork

- **Keep the diff against upstream small**, so rebases stay cheap. When pulling in a new upstream release,
  re-apply the patches and the tree-wide JSR-330 annotation migration (see
  [docs/architecture.md](docs/architecture.md#plexus-di-replaced-by-jsr-330)). Do not reformat or refactor
  unrelated upstream code, and keep the upstream package `org.sonatype.central.publisher` unchanged.
- **New behavior belongs in `ch.admin.bit.jeap.central.publishing`**, called from the smallest possible hook in
  the upstream code.
- **Mark every intentional deviation from upstream** in the source with `// Patched compared to upstream repo`
  and describe it in [docs/architecture.md](docs/architecture.md). When the patch set changes, update that page to
  the current diff.
- **Do not reintroduce Plexus DI.** New components are `@Named`/`@Inject` from `javax.inject` (not
  `jakarta.inject`, because the plugin has to keep running on Maven 3). `sisu-maven-plugin` indexes them into
  `META-INF/sisu/javax.inject.Named`. `@Mojo` and `@Parameter` stay as they are: they feed the plugin descriptor.

## Versioning and publishing

These deviate from the usual jEAP conventions:

- `pom.xml` carries the release version itself, without `-SNAPSHOT`. Every change that reaches master raises it,
  and Renovate raises it with each dependency update. Every master build is a release
  (`buildNumberGenerator: NONE`, `-P maven-central-publish`).
- The version is the fork's own semantic version, not upstream's. Do not go back to four-part versions such as
  `0.11.0.1`: not every tool that consumes the version can parse them.
- A version on Maven Central can never be deleted or replaced, so a version that reaches master has to be new.
- The `maven-central-publish` profile is a copy of the one in `jeap-internal-spring-boot-parent`, because this
  repository's parent is upstream's `buildsupport`. Keep it in step with the parent's profile.
- The profile publishes with the **last release** of this plugin (`jeap-central-publishing-maven-plugin.version`),
  never with the version being built, because Maven resolves an extension before the build starts. A fix to
  publishing therefore takes effect from the release after the one that contains it.

## Tests

The suite is meant to be good enough to auto-merge dependency updates, so it is organized around what an upgrade
can break:

- `ComponentWiringTest` checks the component index against the plugin descriptor. The harness brings its own
  container, so no other test notices a component that lost its `@Named`.
- `PublishMojoIntegrationTest` drives the `publish` goal against `StubPortal` over real sockets, which covers
  `httpclient5` and Jackson. Variants of the mojo configuration live in
  `src/test/resources/unit/publish-project-*/pom.xml`.
- `ArtifactDeferrerImplTest` covers the snapshot path and the legacy `maven-*` artifact API.
- `HashUtilsImplTest` pins the bundle checksums against the JDK's digests, and `PurlUtilsImplTest` the purl
  parsing, where a Guava or `packageurl-java` upgrade would silently change the output.
- No test runs the plugin inside a real Maven, and `waitMaxTime` is untested, because the plugin raises anything
  below its 1800 s default.

Writing mojo tests with the maven-plugin-testing-harness:

- Use its JUnit Jupiter extension (`@MojoTest`, `@InjectMojo`), not `AbstractMojoTestCase` or `MojoRule`.
- Tests that use Maven's real artifact installer need `@MojoTest(realRepositorySession = true)`, because
  Maven 3.10 requires the repository session while staging. Set the `LegacySupport` session in the test method
  after the mojo is injected, and clear it in `@AfterEach`.
- The harness sets up its mocked `MavenSession` again while injecting the mojo. Stub the session (projects,
  settings, result) inside the test method, not in `@BeforeEach`. Properties that the test pom refers to with
  `${...}` must be set on `session.getUserProperties()` in `@BeforeEach`, before the mojo is configured.
- The harness leaves `${...}` unresolved in `File` parameters of the test pom. Steer working directories through
  the build directory of the project in the session, as `PublishMojoIntegrationTest` does.
