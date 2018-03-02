# Your Git Workflow
Welcome to the fabulous (and sometimes intimidating) world of Git! So don't worry, I (James) will be here to help you along this path. This walk-through will cover [fork](https://help.github.com/articles/fork-a-repo/)/[clone](https://help.github.com/articles/cloning-a-repository/)/[add](https://help.github.com/articles/adding-a-file-to-a-repository-using-the-command-line/)/[commit](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)/[push](https://help.github.com/articles/pushing-to-a-remote/)/[pull](https://help.github.com/articles/about-pull-requests/)

This covers the basic states a file can be in on git version control
![git_basics](https://git-scm.com/book/en/v2/images/lifecycle.png "basic git diagram")
This guide assumes you have already set up your username and email and have an account on github.


## Basic Workflow

### Keeping up to Date
1. Pull the changes from the origin repository (master branch) to your local copy on your virtual machine. This will make it so if there were any changes to the online repository that were made by me on another computer, you will also have those changes on your local computer that you are working on.
    - `git pull upstream master`

### Make Changes and Commit Them
1. After you've made changes to `code_snippets.py`, save the file in atom, and type the following in the terminal (assuming you are in the directory that contains `code_snippets.py`, if you don't remember how to change directories in your terminal, see [here](http://swcarpentry.github.io/shell-novice/02-filedir/)
    - `git add code_snippets.py`
2. Commit those changes
    - `git commit -m 'informative message about the change you made'`
3. Push the changes to your origin master repository
    - `git push origin master`

You made it! :1st_place_medal: 
