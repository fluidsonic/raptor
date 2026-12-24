# Publishing a release to Maven Central is a manual Gradle run

How a new raptor version gets published. Read this before releasing, or when a tag exists but the version is missing on Maven Central.

**Pushing a tag or creating a GitHub release publishes nothing.** The only workflow file, `.github/workflows/publish.yaml.disabled`, is switched off by its name and outdated (it sets up Java 1.8). Someone runs the upload from a local checkout.

**Before publishing:** raise the version in `fluidLibrary(...)` in the root `build.gradle.kts` and add a dated section to `CHANGELOG.md`. Release tags carry no `v` prefix.

The `io.fluidsonic.gradle` plugin applied in the root `build.gradle.kts` provides the publishing tasks:

- **Maven Central:** the Sonatype repository is registered only when both `SONATYPE_USERNAME` and `SONATYPE_PASSWORD` are set as environment variables (a Central Portal user token). `./gradlew publishToSonatype closeSonatypeStagingRepository` then uploads all modules into one staging deployment. Closing it does not release it: that is a separate step in the Central Portal.
- **GitHub Packages:** registered only when `GITHUB_PACKAGES_AUTH_TOKEN` is set, as an environment variable or a Gradle property. Plain `publish` uploads to every registered repository.
- **Signing:** all publications are signed, so the Gradle `signing.*` properties are needed.

The sister repository fluid-gradle has a checked script for its own release, `scripts/publish.sh`. It shows the full sequence, including releasing the deployment. It works for that repository only; there is no such script here yet.

**Confirm a release** by its version in `https://repo1.maven.org/maven2/io/fluidsonic/raptor/raptor-core/maven-metadata.xml`, not by the tag. Central can take a while to serve it.

How to invoke the wrapper: `running-the-build.md`.
