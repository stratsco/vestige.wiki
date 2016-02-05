# Linear Git History

## Steps to follow for a linear git history:

### Step 0.

```terminal
  brew update && brew install hub
  for x in $(chruby | cut -c 3- | awk '{print $1}'); do chruby $x && gem install git-up hitch ; done;
```

### Step 1. Create your feature-branch & Pull Request

```terminal
  git checkout feature-branch
  # do work. create commits.
  # when ready to create a pull request
  git checkout master
  git pull --rebase --prune # or gpr
  # if you don't have commits to squash
  git checkout feature-branch
  git rebase master
  # if you do have commits to squash
  git rebase --interactive master
  # follow instructions on screen to squash or fixup commits
  git push origin feature-branch --force
  git pull-request
```

### Step 2. Merging branch

```terminal 
  git checkout master
  git pull --rebase --prune # or gpr
  git checkout feature-branch
  git rebase master
  git push origin feature-branch --force
  git checkout master
  git merge feature-branch
  git push origin master
  git push origin --delete feature-branch # delete the remote feature branch
  git branch -D feature-branch # delete the local feature branch
```