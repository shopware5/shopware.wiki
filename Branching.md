## General information

**We are using Conventional Commits**

[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

Conventional Commits is a standard way of formatting commit messages in software development. It helps teams communicate changes effectively, automate release notes, and improve collaboration. By using predefined types and scopes, such as feat for new features and fix for bug fixes, it simplifies the process of tracking and understanding code changes.
Examples:

* fix/resolve_issue_with_user_login_validation
* feat/Implement_user_profile_image_upload_functionality

## Branching model Shopware 5

In the Shopware 5 core project there are main branches for every major version like 5.6 or 5.7. Your new development branch should be based on the latest state of this main branch. Every work done, should target the main branch of the current released major version. Except when there is a release planned.

If a release is planned, the work on the main branch stops, so a package could be build, which in best case does not change anymore. At the same time a temporary branch next is created, which will be the target branch for all new work during the release phase. The next branch will be used from the time the release is prepared until one or two weeks after the release date. This is precaution in case a serious issue has broken the release and needs a quick fix within an additional release. After this transition period, the next branch is merged back into the main branch and the work will go on as usual.
