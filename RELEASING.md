# Releasing on Maven Central

The projects of this organization are published on Maven Central in the `io.github.xmlschema11` group.
Each repository has a Release workflow, which builds and signs the jars, publishes them on Maven Central, and creates the tag and the GitHub release.

## Once for the organization

1. Create an account on the [Central Portal](https://central.sonatype.com), and verify the `io.github.xmlschema11` namespace (see [Namespace](https://central.sonatype.org/register/namespace/)).
2. Generate a user token in the Central Portal (View Account, Generate User Token).
3. Create a GPG key for the releases, and publish it on a key server, for example:
   ```
   gpg --keyserver keyserver.ubuntu.com --send-keys <key id>
   ```

## Once for every repository

1. In the settings of the repository, create the `maven-central` environment, with the people who can approve a release as required reviewers, and add these secrets to it:
   - `GPG_PRIVATE_KEY`: the output of `gpg --armor --export-secret-keys <key id>`
   - `GPG_PASSPHRASE`: the passphrase of the GPG key
   - `CENTRAL_USERNAME` and `CENTRAL_PASSWORD`: the username and the password of the user token
2. In the settings of the repository, enable the release immutability.

## Every release

1. Check that the tests passed for the last commit of the `main` branch.
2. Run the Release workflow on the `main` branch (Actions, Release, Run workflow), with the version to release (for example `1.2.3`).
3. Approve the deployment to the `maven-central` environment.

The workflow publishes the version on Maven Central only if the Central Portal validates it, and creates the tag and the GitHub release only after that.
It can take some minutes before the new version is available on Maven Central.

A published version can't be changed or deleted: if the workflow fails after the publication on Maven Central, create the tag and the GitHub release by hand.

## Checking a release

The jars are reproducible, and every GitHub release contains their `.sha512` files.
The `RELEASING.md` file of each repository tells how to build the same jars again.
