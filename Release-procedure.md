Full release

 1. Command line: Tag the commit you want to release (typically the tip of develop):
 git tag vX.Y.Z
 git push origin vX.Y.Z
 2. GitHub Actions builds, tests, and creates a draft GitHub Release with auto-generated release notes and .nupkg files attached.
 3. GitHub UI: Go to Releases, review and edit the release notes, click Publish release.
 4. GitHub Actions pauses and notifies the nuget-release environment reviewers — approve the deployment in the Actions UI.
 5. GitHub Actions pushes .nupkg files to NuGet.org.
 6. Editor: Bump VersionPrefix in Directory.build.props, commit and push.

Prereleases

Same steps, just use a prerelease tag format:

 git tag vX.Y.Z-beta1
 git push origin vX.Y.Z-beta1

GitHub Actions will automatically mark the draft as a prerelease when the tag contains a hyphen. Prerelease suffixes can be anything: -beta1, -rc1, -develop00574, etc.
