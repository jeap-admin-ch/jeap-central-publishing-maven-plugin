# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). The version of this fork is
its own semantic version. Up to 0.11.3 it was the major and minor version of the upstream release the fork is
based on, plus a fork revision; since then it no longer follows upstream's. Releases before 0.11.0.1 are not
documented here. Up to 0.11.0.2 the fork revision was a fourth version part, which not every tool consuming the
version could parse.

## [0.44.0] - 2026-12-31

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.25.0 → 1.26.1 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.42.0 → 0.43.0 (minor)

## [0.43.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.24.0 → 1.25.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.41.0 → 0.42.0 (minor)

## [0.42.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.39.0 → 0.41.0 (minor)

## [0.41.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.23.0 → 1.24.0 (minor)

## [0.40.0] - 2026-12-30

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.10.1 → 2.11.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.38.0 → 0.39.0 (minor)

## [0.39.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.21.0 → 1.23.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.37.1 → 0.38.0 (minor)
- **org.apache.maven.plugins:maven-invoker-plugin**: 3.10.1 → 3.11.0 (minor)

## [0.38.0] - 2026-12-23

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.20.0 → 1.21.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.36.0 → 0.37.1 (minor)
- **org.apache.maven.plugins:maven-source-plugin**: 3.4.0 → 3.5.0 (minor)

## [0.37.1] - 2026-12-22

### Fixed
- Use `com.google.code.findbugs:jsr305` 3.0.2 again. 3.0.2-oracle-00001 is not on Maven Central, so resolving the
  plugin there failed. Renovate no longer proposes oracle builds of it.

## [0.37.0] - 2026-12-22

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.19.0 → 1.20.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.35.0 → 0.36.0 (minor)

## [0.36.0] - 2026-12-20

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.18.0 → 1.19.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.34.0 → 0.35.0 (minor)

## [0.35.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.17.0 → 1.18.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.33.0 → 0.34.0 (minor)

## [0.34.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.16.0 → 1.17.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.32.0 → 0.33.0 (minor)

## [0.33.0] - 2026-12-17

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.15.0 → 1.16.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.31.0 → 0.32.0 (minor)

## [0.32.0] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.14.0 → 1.15.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.30.0 → 0.31.0 (minor)

## [0.31.0] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.13.0 → 1.14.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.29.0 → 0.30.0 (minor)
- **com.fasterxml.jackson.core:jackson-databind**: 2.23.0 → 2.23.1 (patch)
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.6 → 5.7 (minor)

## [0.30.0] - 2026-12-13

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.12.0 → 1.13.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.28.0 → 0.29.0 (minor)
- **org.apache.maven:maven-plugin-api**: 3.10.2 → 3.10.3 (patch)
- **org.apache.maven:maven-compat**: 3.10.2 → 3.10.3 (patch)
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.5 → 5.6.6 (patch)

## [0.29.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.11.0 → 1.12.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.27.0 → 0.28.0 (minor)

## [0.28.0] - 2026-12-09

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.10.0 → 2.10.1 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.10.0 → 1.11.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.26.0 → 0.27.0 (minor)
- **org.codehaus.plexus:plexus-utils**: 3.6.4 → 3.7.0 (minor)

## [0.27.0] - 2026-12-06

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.9.0 → 1.10.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.25.0 → 0.26.0 (minor)
- **com.google.code.findbugs:jsr305**: 3.0.2 → 3.0.2-oracle-00001 (patch)

## [0.26.0] - 2026-12-03

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.7.0 → 1.9.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.24.0 → 0.25.0 (minor)
- **org.codehaus.mojo:build-helper-maven-plugin**: 3.8.0 → 3.9.0 (minor)
- **org.codehaus.mojo:exec-maven-plugin**: 3.7.0 → 3.8.0 (minor)

## [0.25.0] - 2026-12-03

### Added
- Releases are published to Maven Central again, with the `maven-central-publish` profile of the other jEAP
  open-source repositories; the last release there was 0.7.0.1. Upstream's unused `publish` profile is gone.
- `publiccode.yml`.

## [0.24.0] - 2026-11-29

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.6.0 → 1.7.0 (minor)
- **org.mockito:mockito-core**: 5.24.0 → 5.25.0 (minor)

## [0.23.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.5.0 → 1.6.0 (minor)

## [0.22.0] - 2026-11-26

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.9.0 → 2.10.0 (minor)

## [0.21.0] - 2026-11-25

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.4.0 → 1.5.0 (minor)

## [0.20.1] - 2026-11-22

### Dependencies
- **org.apache.maven:maven-plugin-api**: 3.10.1 → 3.10.2 (patch)
- **org.apache.maven:maven-compat**: 3.10.1 → 3.10.2 (patch)

## [0.20.0] - 2026-11-19

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.3.2 → 1.4.0 (minor)

## [0.19.0] - 2026-11-18

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.2.0 → 1.3.2 (minor)
- **org.codehaus.plexus:plexus-utils**: 3.6.2 → 3.6.4 (patch)

## [0.18.0] - 2026-11-15

### Dependencies
- **org.eclipse.sisu:sisu-maven-plugin**: 1.1.1 → 1.1.2 (patch)
- **org.codehaus.mojo:license-maven-plugin**: 2.8.0 → 2.9.0 (minor)
- **org.apache.maven:maven-plugin-api**: 3.10.0 → 3.10.1 (patch)
- **org.apache.maven:maven-compat**: 3.10.0 → 3.10.1 (patch)
- **org.codehaus.mojo:build-helper-maven-plugin**: 3.7.0 → 3.8.0 (minor)
- **org.codehaus.mojo:exec-maven-plugin**: 3.6.4 → 3.7.0 (minor)

## [0.17.0] - 2026-11-11

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.1.1 → 1.2.0 (minor)
- **org.apache.commons:commons-lang3**: 3.21.0 → 3.22.0 (minor)
- **com.fasterxml.jackson.core:jackson-databind**: 2.22.4 → 2.23.0 (minor)

## [0.16.0] - 2026-11-09

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.7.1 → 2.8.0 (minor)
- **com.google.guava:guava**: 33.7.2-jre → 33.8.0-jre (minor)
- **org.codehaus.mojo:build-helper-maven-plugin**: 3.6.2 → 3.7.0 (minor)

## [0.15.5] - 2026-10-27

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.1.0 → 1.1.1 (patch)

## [0.15.4] - 2026-10-27

### Dependencies
- **org.jacoco:jacoco-maven-plugin**: 0.8.15 → 0.8.16 (patch)

## [0.15.3] - 2026-10-21

### Dependencies
- **org.eclipse.sisu:sisu-maven-plugin**: 1.1.0 → 1.1.1 (patch)

## [0.15.2] - 2026-10-18

### Dependencies
- **com.fasterxml.jackson.core:jackson-databind**: 2.22.3 → 2.22.4 (patch)

## [0.15.1] - 2026-10-11

### Dependencies
- **org.apache.httpcomponents.client5:httpclient5**: 5.6.4 → 5.6.5 (patch)

## [0.15.0] - 2026-10-01

### Dependencies
- **org.apache.maven:maven-plugin-api**: 3.9.16 → 3.10.0 (minor)
- **org.apache.maven:maven-compat**: 3.9.16 → 3.10.0 (minor)

## [0.14.1] - 2026-10-01

### Fixed

- Remove local repository metadata and tracking files before generating release bundle checksums, so Maven
  3.10 does not produce bundles rejected by Central with "content that does NOT have a .pom file".

## [0.14.0] - 2026-09-30

### Dependencies
- **com.google.guava:guava**: 33.7.1-jre → 33.7.2-jre (patch)
- **org.apache.commons:commons-lang3**: 3.20.0 → 3.21.0 (minor)

## [0.13.0] - 2026-09-23

### Dependencies
- **org.mockito:mockito-core**: 5.23.0 → 5.24.0 (minor)
- **com.fasterxml.jackson.core:jackson-databind**: 2.22.2 → 2.22.3 (patch)

## [0.12.0] - 2026-09-17

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.0.3 → 1.1.0 (minor)

## [0.11.3] - 2026-09-17

### Changed

- Number the fork revision as the patch version (`0.11.3` instead of `0.11.0.3`): the four-part version of the
  earlier releases is not parsable by every tool that consumes it.

### Removed

- The copy of upstream's `pom.xml`, its `pom.properties` and a `MANIFEST.MF` of upstream's sources jar under
  `src/main/resources/META-INF`. They came in with the initial import of the fork, were packaged into the jar
  under upstream's coordinates, and nothing read them.

### Dependencies

- **ch.admin.bit.jeap:jeap-license-template**: 1.0.2 → 1.0.3 (patch)
- **org.sonatype.plugins:nexus-staging-maven-plugin**: 1.6.13 → 1.7.0 (minor)

## [0.11.0.2] - 2026-09-17

### Fixed

- Compile the plugin's classes for Java 11. They are scanned at runtime by the sisu class scanner of the
  Maven that runs the plugin, which bundles an ASM as old as that Maven: Maven 3.9.9 skipped the Java 25
  class files of 0.11.0.1 without an error, leaving every component of the plugin unbound, and publishing
  failed with `No implementation for MojoUtils was bound`.

## [0.11.0.1] - 2026-09-17

### Added

- Configurable connect and socket timeouts for the requests to the Central Publisher Portal, with retries on
  transient failures, and reconciliation of a failed duplicate deployment against the components published on
  Maven Central.

### Changed

- Rebase the fork on upstream 0.11.0.
- Recognize this fork's own coordinates in the lifecycle participant that binds the `publish` goal to the
  `deploy` phase.
- Declare the plugin's components as JSR-330 beans instead of Plexus components.
