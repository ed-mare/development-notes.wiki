#### Links

- https://www.atlassian.com/git/tutorials/using-branches

#### .gitignore

- Help - https://www.atlassian.com/git/tutorials/gitignore
- Templates - https://github.com/github/gitignore

```shell
# ignore /tmp and all its files
/tmp

# ignore all files in reports but .keep
/reports/*
!/reports/.keep

# ignore logs directories at all levels, i.e.,
# logs/debug.log
# build/logs/foo.bar
logs/

# ignore debug.log at all levels, i.e.,
# debug.log
# logs/debug.log
debug.log
```

#### Configs

```shell
# list all
git config -l
```

##### User

```shell
# Set globally
git config --global user.name "Mr. Foo"
git config --global user.name # => "Mr. Foo"
git config --global user.email mrfoo@bar.com
git config --global user.email # => "mrfoo@bar.com"

# Set for a specific repository
cd /myproject
git config user.name "Mr. Bar"
git config user.name # => "Mr. Bar"
git config user.email mrfoo@bar.com
git config user.email # => "mrfoo@bar.com"
```

#### Diff / Patching

```shell
# get diffs
git diff 0da94be  59ff30c > my.patch

# apply patch
git apply my.patch

# Getting "patch does not apply"? 
# The --reject option will instruct git to not fail if it 
# cannot determine how to apply a patch, but instead to apply 
# the individual hunks it can apply and create reject files (.rej) 
# for hunks it cannot apply. Additionally, --whitespace=fix will 
# warn about whitespace errors and try to fix them.
git apply --reject --whitespace=fix my.patch

# get name of files with uncommitted changes to run tests, etc.
bundle exec rspec $(git diff --name-only spec/)
bundle exec rubocop $(git diff --name-only)
```

#### Undo

```shell
# Undo before adding
git checkout <file>  

# Undo add before commit
git reset <file>  
# or...
git rm --cached <file>

# remove last unpushed commit and keep changes
git reset --soft HEAD~1 <file>

# remove last unpushed commit and discard changes
git reset --hard HEAD^ <file>

# recover files accidentally deleted that have been pushed
git checkout <last commit with files>^ -- <path to deleted folder or file>

# checkout old revision 
git checkout <revision> <file>

# Amending the most recent unpushed commit message
git commit --amend -m "New commit message"
```

#### Delete

```shell
# Delete a directory recursively
git rm -r <directory>
git commit -m "I just removed a directory."
```

#### Branches

```shell
# list all branches
git branch

# Switch to branch
git checkout <branch>

# Create a new branch and second line switches to branch
git branch <branch>
git checkout <branch>

# Create and switch in one go
git checkout -b <new-branch>

# Delete branch
git branch -d <branch>
```

#### Merge

```shell
# Merge branch into master
git checkout master
git pull origin master
git merge <branch name>
git push origin master
```

#### Logs

```shell 
# get last 30 logs 
git log -n30 

# get last 30 logs and show changed files
git log -n30 --stat
``` 

#### Get History of File 

```shell 
git log --follow -p -- file

# show changes in each commit
git log -n 10 -p path/to/file

# last ten edits to file
git log -n 10 path/to/file

# Then view the file 
git show <rev> /path/to/file
``` 

### Remote Origin Url

```shell
# show
git remote show origin
git remote -v

# change
git remote set-url origin git@hostname:USERNAME/REPOSITORY.git
```

### Troubleshooting

##### Can't connect?

```shell
# Use --verbose, i.e.,
git clone --verbose git@github.com:USERNAME/REPOSITORY.git

# Use -T (Disable pseudo-tty allocation). Some servers could abort
# the transaction entirely if a text-terminal (tty) is requested.
# Add or reduce v flags for verbosity.
ssh -vvvT -p 443 git@altssh.gitlab.com
ssh -vvvT -p 443 git@ssh.github.com
```

##### Getting 'object file ... is empty ... (is corrupt)'

Note - it seems to be caused by Atom editor &mdash; after a commit is made and the editor is reopened with changes tabs open???

```shell
error: object file .git/objects/a4/3659000b259a8914e4088b7ce743e27f25b590 is empty
error: object file .git/objects/a4/3659000b259a8914e4088b7ce743e27f25b590 is empty
fatal: loose object a43659000b259a8914e4088b7ce743e27f25b590 (stored in .git/objects/a4/3659000b259a8914e4088b7ce743e27f25b590) is corrupt
```

FIRST make a copy of your directory. Then run:

```shell
find .git/objects/ -type f -empty | xargs rm
git fetch -p
git fsck --full

# The one liner...
find .git/objects/ -type f -empty | xargs rm; git fetch -p; git fsck --full
```