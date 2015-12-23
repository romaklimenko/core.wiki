Remove all untracked files and directories:

``` git clean -f -d :/ ```

Remove all untracked and ignored files:

``` git clean -f -d -X :/ ```

Preview what will be deleted:

``` git clean -f -d -X --dry-run :/ ```

Publish local branch to remote:

``` git push -u origin branch_name ```

Create a feature branch from master:

``` git checkout -b feature/name ```