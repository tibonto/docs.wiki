This activity sets up all the requirements of an ontology in a source control system such as GitHub. The built repository should allow for maintaining history, branches, tags, release, issues, and a wiki.
1. Choose a `projectID` by following this pattern: `<domain|project|subject>-onto`. This is the identifier of the ontology and will be referred to from different locations.
2. Choose a human-friendly and meaningful name for the ontology. 
3. Create a repository with `projectID` as name and, set the license to GPL v3, and set it to the public.
4. Create a project under the organization’s account, set it to bug triage and public.
5. Link the repository and the project.
6. Create an initial version of the required docs: metadata file, ontology file, and README file
7. Create a team and name it as: `<projectID>-team`
8. Choose and add to the team admins and members
9. Add the team to the repository as the writer and also add the team to the project. Those who are not in the team may be added as collaborators.
10. Create branches, use `vX.Y.Z` pattern in forwarding release approach, .e.g., if you develop for release 1.1.5 and at the same time some of your team members are developing for release 2.0.0 create a branch for v1.1.5 and another for v2.0.0. **The first branch should be v0.0.1**.
11. Set up and test push policies so that no committer is able to directly push to the master branch.
In repository settings, go to `branches -> Add rule` enter `master` in the `Branch name pattern` field and then 1) enable `Require pull request reviews before merging` and set required approvals to 1 (or more if you want) to force the people to create pull requests and have one approval before merging to master and 2) enable `Restrict who can push to matching branches` and set the user to the maintainer of the ontology.
12. Initiate the wiki page and populate it with the ontology name, a short description, the objectives, the project name, the detailed list of competency questions, the targeted domain of knowledge, and potential audience and use cases, as well as mechanisms for contact and contribution.
13. If the project needs to have a visiting page and the visiting page will be managed under the registry’s administrative realm, initiate the [Create a visiting page](Create-a-visiting-page) process.