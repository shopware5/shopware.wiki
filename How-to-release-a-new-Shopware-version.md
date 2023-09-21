# Preparation

## Upgrade.md

Make sure that, the [UPGRADE.md](https://github.com/shopware/shopware/blob/5.7/UPGRADE-5.7.md) file is up-to-date
and has the correct version

There should be at least a heading for each version with a link to the change from the version before. [Example](https://github.com/shopware/shopware/blob/v5.7.14/UPGRADE-5.7.md#5714)

## New version in the Shopware Business Platform (SBP)

Ping a Shopware employee, to create the new version in the SBP.
This is needed for the extension store and plugin manufacturers. 

# Run package test pipeline

Make sure that the [package test suite](https://github.com/shopware5/package-testsuite) is running and green.

# Manual package test

- Go to the ['create release package'](https://github.com/shopware5/shopware/actions/workflows/create-release.yml) job and start the workflow manually
- Go to the ['create update package'](https://github.com/shopware5/shopware/actions/workflows/create-update.yml) job and start the workflow manually
- Download the artifacts of both jobs
- You may need to adjust the version manually in those places:
  - engine/Shopware/Kernel.php
  - recovery/install/data/version
- Start manual testing

# Release

- Create a new tag `GIT_COMMITTER_DATE="$(git show --format=%aD | head -1)" git tag -s -a v5.7.20 -m "Tag version 5.7.20"`
- `git push --tags`

This will trigger the [release workflow](https://github.com/shopware5/shopware/blob/5.7/.github/workflows/create-release.yml).
After the action is finished, a new release is created as draft.

Go to the [release page](https://github.com/shopware5/shopware/releases) and open the edit mode of the draft release.

Press the button ![image](https://github.com/shopware5/shopware/assets/6985627/87138790-64d7-4d0a-a8e9-bd180f990d97) to create the changelog. Check the generated changelog and publish the release.

The action of the [release cache](https://github.com/shopware5/shopware-release-cache) should be executed, to make the release available for the auto-updater.