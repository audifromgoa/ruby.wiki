## Basic commands for Git

- **git pull** origin master
  - sync the local repository
- **git push** origin master
  - pushing the remote repository
- **git add**
  -  adding new element
- **git clone**
- **git commit** -v
  - commit the code in local repository with details in the initial editor to remind what the changes are

## Some aliases in bash

- `gfo='git fetch origin'`
- `gl='git log'`
- `glgga='git log --graph --decorate --all'`
- `gpo='git pull origin $1'`
- `gpom='git pull origin master'`
- `grep='grep  --color=auto --exclude-dir={.bzr,CVS,.git,.hg,.svn}'`
- `grso='git remote show origin'`

## Some aliases in gitconfig file

```
[alias]
  co = checkout
  ci = commit --verbose
  ca = commit --verbose -a
  st = status -sb
  br = branch
  hist = log --color --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short
  type = cat-file -t
  dump = cat-file -p
  visual = gitk
  unadd = reset HEAD
  clog = --no-pager log --color --oneline --decorate --graph
  gap = add --patch
  c = commit
  ut = ls-files --others --exclude-standard
  aa = !git add . && git add -u && git status
  ll = --no-pager log --stat --abbrev-commit
  sb = show-branch --color
  count = shortlog -sn
  vd = !git d
  lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)%Creset' --abbrev-commit --date=relative
  lg1 = log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all
  lg2 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(bold yellow)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)' --all
  lg = !"git lg1"
  d = difftool
  gpr = !sh -c \"git fetch origin pull/${1}/head:pr/${1}_${2}\" -
```

## General work flow

Generally we will want to do this cycle over and over again.

* git branch 
That will show what branch we are on, we need to know this to know where
we are and what we are doing

* git pull origin <branch name>

We will want to pull the branch that we are on from the repository.

* make your changes

Of course we want to do some work

* git add <your changes>
* git commit -v
You want to commit your work
* git push origin <branch you are on>
Of course you want to share your work

