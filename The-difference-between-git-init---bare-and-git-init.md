### Git init (normal git init)
The repository created by `git init` command is called working directory. There are two things in the folder of the repository (the folder you apply `git init` command):
- `.git` folder with all the git related revision history of your repo.
- A working tree or checked out copies of your project files.

### Git init --bare
The repository created by `git init --bare` command is called bare repository. The difference are:
- Bare repository contains no working or checked out copies of your source file.
- Bare repository store git revision history of your repo in the root folder of your repository instead of in a `.git` folder.

### Usage
#### git init
A repository created with `git init` is for working. If you're starting a project in a folder of your dev machine where you will add, edit, and delete files, then use `git init`.

#### git init --bare
A repository created with `git init --bare` is for sharing. If you are collaborating with a team of developers, and need a place to share changes to a repo, then you will want to create a bare repository in centralized place where all users can push their changes (often the easy choice is github.com). Because no one ever makes edits directly to files in the shared bare repo, a working tree is not needed.

This info is from [this article](http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/).