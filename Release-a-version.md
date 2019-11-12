When a stable version of the ontology is ready to be rolled out, this activity should be performed to orchestrate the steps required.
1. Check out the master branch and pull from the remote.
2. Make sure all the required documents/artifacts are in place and correct.
3. Make sure that the wiki is updated and correct; see the [Create a project](Create-a-project) and [Make and apply changes](Make-and-apply-changes) processes.
4. If during the release process documents and files have been changed or a merge has been conducted, commit and push to the remote.
5. On the project’s admin console (e.g. GitHub) create a release, set the version number according to the [semantic versioning scheme](https://semver.org/) and provide an itemized **release note** based on the changes that have been made since the previous release. These can be a short and human-friendly version of the resolved issues.
    1. **Do not use the same labels for branches and release tags. It makes merging between branches difficult/ambiguous. Use v<version> for branches and r<version> for releases.**
6. Check the release by downloading it and going through all the important documents.
7. Initiate the [Register a project](Register-a-project) process to update the records.