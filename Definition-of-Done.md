As the core developers and maintainers of cloudigrade (and its related projects), we aim to meet the following criteria before we consider work tracked in issues to be "done":

- all CI pipeline job checks pass
- internal developer documentation is updated
- code review is complete, and peer developers have approved the merge request
- acceptance criteria have been checked by someone other than the author
- integration tests are updated and passing
- public user-facing documentation is updated

### FAQ

- Q: Who approves merge requests?
    - A: Peer developers approve merge requests upon completing code review.

- Q: When do we merge to master, and who does it?
    - A: If integration test updates are necessary, QE verifies that the updated tests pass, verifies that the Acceptance Criteria are complete, and then merges (or coordinates with someone to merge).

        Changes that should not visibly affect the user experience (e.g. code cleanup, "quality of life" refactoring, preparations for future features) or that the team agrees do not require integration tests may be merged by the author once peers approve the merge request.

- Q: How do we verify documentation, and who does it?
    - A: Public user-facing documentation should be reviewed by at least one subject matter expert, preferably a developer who is familiar with the change. We currently only have an informal, verbal approval process for docs.

- Q: When do we close an issue, and who does it?
    - A: We may close an issue only when *all* appropriate DoD criteria are met. QE generally handles this following the merge step, but for changes that should not visibly affect the user experience (same as above), a peer to the author may close after merging and verifying.

- Q: When do we deploy to production?
    - A: We do not follow a regular schedule for releasing to production; we release as soon as we feel there is value to deliver.

- Q: How do we decide to deploy to production, and who does it?
    - A: **The master branch is considered golden. At any time, master should be able to be deployed at least to the staging environment if not directly to production, barring any critical, newly-discovered bugs.**

         We will tag for a release any time we are confident that there are no new unverified changes in the master branch. The tag's release notes should include a list of key changes since the previous tag. Only designated contributors have the ability to create these tags. Once the tagged version successfully deploys to our stage environment, we seek feedback from the team for any additional verification and informal smoke testing, and then one of the designated contributors may deploy to production.

         This also means that if some changes merge to master that *implicitly* depend on other not-yet-merged changes, we may ship the merged work *without* those other changes. For this reason, it is critically important for issues to be **defined and completed holistically**. If you are defining multiple stories that "must go together", then you should revise your plan and combine those into a single "shippable" story.