## Full release
Full releases are the Nugets built from the master branch. AppVeyor is configured to create Nuget-packages with a proper version number on commits (and PRs) on the master branch.

1. Github UI: Click "New pull request" -> base = master, compare = develop, title = version number, click "Create pull request" (then wait for AppVeyor to complete the build: the build is canceled if merged too soon and looks bad in the PR list)
2. Github UI: In the PR, tick for "Create a merge commit", click "Merge pull request", click "Confirm merge" (then wait for AppVeyor to complete the build)
3. Github UI: Create and tag release in master branch:
   - Name tag in format "vX.Y.Z" @ target = master (NOTE: change from develop selected by default!)
   - Check title and content layout against earlier releases for consistency
   - Upload Nugets from https://ci.appveyor.com/project/andersnm/exceldatareader/build/artifacts
4. Nuget.org: Upload Nugets from AppVeyor, use the defaults
5. Command line: Merge the merge commit back to develop. From local develop directory:
   - git fetch
   - git pull origin master
   - git push
6. Editor+TortoiseGit: Bump version numbers in ExcelDataReader.csproj and ExcelDataReader.DataSet.csproj immediately, commit and push

NOTE: I wish to avoid the merge commit in steps 1-2 when merging master into develop - I'm sure its possible from the cmd, but haven't figured it out yet. So I use the Github UI to merge develop into master, which creates a merge commit. The merge commit brings the master ahead of develop, but is merged back to develop immediately from the cmdline in step 5.

Do not ever squash or rebase from the Github UI when merging develop into master and vice-versa! Doing so will create a "master is X commits ahead, X commits behind develop" situation.

## Prereleases
AppVeyor creates Nuget-packages with a prerelease version suffix based on the branch name and build number.

1. Github UI: Create and tag release in develop branch
   - Name tag in format "vX.Y.Z-developWWWWW" @ target = develop. WWWWW is the build number from AppVeyor
   - Check title and content layout against earlier releases for consistency
   - Tick the "Prerelease" checkbox
   - Upload Nugets from https://ci.appveyor.com/project/andersnm/exceldatareader/build/artifacts
2. Nuget.org: Upload Nugets from AppVeyor, use the defaults