# Releasing

Releases are cut by hand. The GPG signing key and the Sonatype credentials
live on the maintainer's machine, not in CI, so the deploy runs locally and
the tag and GitHub release follow it.

## Sequence

Run these from a clean checkout of `main` at the commit you intend to ship.

1. **Confirm the version and changelog.** `pom.xml` carries the release
   version (no `-SNAPSHOT`), and `CHANGELOG.md` has a dated section for it.

2. **Warm the GPG agent.** If the agent holds no cached passphrase and the
   build is not attached to a GUI session, signing fails and the build
   stops at the `maven-gpg-plugin` step, reporting that GPG could not
   start its passphrase prompt helper.

   That helper needs a GUI session to launch, so a build detached from the
   terminal -- run in the background, or from a non-interactive
   shell -- cannot
   start one. This is not a misconfiguration, and nothing uploads: the
   build dies at signing, before the publish step.

   Sign something small in the foreground first, which caches the
   passphrase for the agent's cache lifetime (600 seconds by default). The
   deploy reaches signing about half a minute in, so there is ample
   margin:

   ```console
   gpg --batch --yes --local-user A3AE1BD9BAAB4DDE \
       --detach-sign --armor -o /tmp/warm.asc /tmp/warm.txt
   ```

3. **Deploy to Maven Central.** Do this **before** tagging, so a failed
   deploy does not leave a tag pointing at an unpublished version.

   ```console
   mvn clean deploy -P release
   ```

   Wait for `BUILD SUCCESS` and the `Deployment ... was successfully
published` line.

4. **Tag and push.** Use a signed, annotated tag.

   ```console
   git tag -s -m "Release X.Y.Z" X.Y.Z
   git push origin X.Y.Z
   ```

5. **Create the GitHub release as a draft, with the server jar attached.**
   The body is one line pointing at the changelog; the detail belongs in
   `CHANGELOG.md`, not here. The anchor derives from the changelog heading,
   so `## [1.2.3] - 2026-12-18` becomes `#123---2026-12-18`.

   Step 3 already built the jar into `target/`.

   ```console
   gh release create X.Y.Z --draft --title X.Y.Z \
     --notes "See [CHANGELOG.md](https://github.com/barrycaceres/sz-sdk-java-grpc/blob/main/CHANGELOG.md#ANCHOR)" \
     target/sz-sdk-grpc-server.jar
   ```

6. **Publish the draft.**

   ```console
   gh release edit X.Y.Z --draft=false
   ```

   **Create the release as a draft and publish it afterwards, rather than
   publishing it directly and uploading the jar as a second step.** The
   `release: published` event fires the moment a release is published. If
   the jar is still uploading at that point, the `attach-server-jar`
   workflow sees a release with no `*-server.jar` asset, concludes one is
   missing, and spends several minutes rebuilding it -- then overwrites the
   jar that was just deployed with a freshly built one. Drafting first
   closes that window: the asset is attached before the event fires, so the
   backstop correctly does nothing. This is not hypothetical; it happened
   on the 2.2.0 release of `data-mart-replicator`.

   The jar is deliberately **not** published to Maven Central. Through
   1.0.2 it was, attached with a `server` classifier by a
   `build-helper:attach-artifact` execution; that execution was removed in
   1.0.3. It bundles its dependencies without relocating them, so as a
   Maven dependency it dropped a second copy of Netty, Armeria, Guava, the
   AWS SDK and SQLite onto a consumer's classpath. It was also 80.6MB --
   roughly 90% of everything the organization published to Central in
   December 2026, against a monthly size limit of 80MB, while Senzing's own
   code is about 2.5% of its uncompressed contents. The GitHub release is
   the right place for it: people run it, they do not depend on it.

   The last consumer to declare `sz-sdk-grpc:server` as a dependency was
   `eval-tool-server`, archived 2026-07-21 and pinned to 1.0.0, which stays
   on Central.

   The `attach-server-jar` workflow remains a backstop for a release cut
   from the web UI, or an upload that failed. It is not the intended path,
   because it rebuilds the jar rather than shipping the one that was built,
   tested and deployed.

## The private submodule

This repository builds against `sz-sdk-java`, which is a private submodule.
A local release build needs it checked out (`git submodule update --init
--recursive`); the workflows mint a token for it with a GitHub App. If the
backstop workflow fails at checkout, that token is the first thing to check.

## Maven Central publishing limits

Sonatype enforces monthly per-organization limits on release count, total
release size and file count. Check
<https://central.sonatype.com/publishing/usage?org=senzing> before a release
if several have gone out that month. The limits reset monthly; exceeding
them blocks publishing until the next month.
