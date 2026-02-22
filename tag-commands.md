# Tag Commands

## Remove local tag:

<code>git tag -d tag</code>

## Remove remote tag:

<code>git push origin --delete tag</code>

## Show commit IDs and tags

<code>git show-ref --tags</code>

## Show file changes:

<code>git show --stat commit-id</code>

## Show full snapshot of repo at commit, or all existing files in repo at the moment commit was created:

<code>git ls-tree --name-only -r commit-id</code>

## Show file contents:

<code>git show commit-id:filename</code>
