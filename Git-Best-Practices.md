- Develop your feature, preferably making many small commits, one for each file edit or atomic set of edits
- If you want to commit a small edit to an existing commit use `git commit --fixup <COMMIT_HASH>` ([git docs](https://git-scm.com/docs/git-commit))
- Use <a href="http://seesparkbox.com/foundry/semantic_commit_messages" target="_blank">semantic commit messages</a>
  - Use `'pkg: add example:package'`, `'pkg: remove example:package'`, and `'pkg: update packages'`
- Perform a rebase before making a pull request

## The !fixup Workflow

If you want to commit a small edit to an existing commit use `git commit --fixup <COMMIT_HASH>` ([git docs](https://git-scm.com/docs/git-commit))

You should also set `autosquash=true` in your git config: `git config --global rebase.autosquash true`. That way, when you perform a feature branch rebase, any !fixup commits will automatically show up next to the related commit in the rebase view.

## Performing a Feature Branch Rebase

This magic command is your friend: `git rebase -i <BASE>`

While `rebase` is typically used to "rebase" your last few commits onto a different branch, it can also be used in interactive mode to help you squash, rearrange, and rename your commit history before creating a feature pull request.

Running git rebase with the -i flag begins an interactive rebasing session. Instead of blindly moving all of the commits to the new base, interactive rebasing gives you the opportunity to alter individual commits in the process. This lets you clean up history by removing, splitting, and altering an existing series of commits. It’s like git commit --amend on steroids.

Example - Edit the last 5 commits: `git rebase -i HEAD~5`

This opens an editor where you can enter commands (described below) for each commit to be rebased. These commands determine how individual commits will be transferred to the new base. You can also reorder the commit listing to change the order of the commits themselves.

Most developers like to use an interactive rebase to polish a feature branch before merging it into the main code base. This gives them the opportunity to squash insignificant commits, delete obsolete ones, and make sure everything else is in order before committing to the “official” project history. To everybody else, it will look like the entire feature was developed in a single series of well-planned commits.

The general workflow is to squash related commits, remove extra commits (like if you made an edit, then changed your strategy and forgot to revert), and rename any vague commits.

If you are using the !fixup workflow, those should magically appear next to the related commit as a fixup.
