Here is a suggested git workflow for contibuting code/documentation changes
(based on mypy's wiki [Using Git And GitHub][1]):

1. Set up Git on your computer ([instructions][2]).
2. Create a GitHub account (unless you already have one).
3. Navigate to https://github.com/Schweitzer-Engineering-Laboratories/fixedpoint
   and "fork" the repository (icon in the top right of the browser). This gives
   you a clone of the repo hosted at GitHub under your GitHub account.
4. Clone a local copy of your own fork of the repository. This creates a
   directory `fixedpoint` under the current working directory. For example:
```
$ git clone https://github.com/<your-account>/fixedpoint.git
```
5. Change the directory to the original cloned repo (fixedpoint):
```
$ cd fixedpoint
```
6. Create a new branch in the local fixedpoint repo for your changes 
   (replace <branch-name> with a descriptive but short name):
```
$ git checkout -b <branch-name>
```
7. Now commit some changes to your local copy of the repository.
8. Test your changes a bit and fix any bugs you find.
9. Push the changes to the repo hosted under your GitHub account:
```
$ git push -u origin <branch-name>
```
10. Send a pull request according to these instructions:
    https://help.github.com/articles/creating-a-pull-request
11. Now the fixedpoint developers will review and merge your changes. This may 
    take a few days (or more), depending on how busy the developers are.
12. You probably want to check out the master branch again before continuing
    from step 5 for another contribution:
```
$ git checkout master
```

## More information

The above description did not mention some important things such as how to 
fetch and merge changes from the main fixedpoint repo. Read this for more
information:

* https://help.github.com/articles/fork-a-repo

Git tutorials for svn users:

* https://git.wiki.kernel.org/index.php/GitSvnCrashCourse

General git information:

  * [Pro Git (online book)][3]
  * [Introduction to git at GitHub][4]

More about branching in git (it's not like in Subversion):

* http://learn.github.com/p/branching.html
* http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging

Using hg to access git repositories (not verified; please edit this and add a
comment if you try this):

* http://hg-git.github.com/ 
* http://mercurial.selenic.com/wiki/HgGit

[1]: https://github.com/python/mypy/wiki/Using-Git-And-GitHub
[2]: https://help.github.com/articles/set-up-git/
[3]: http://git-scm.com/book
[4]: http://learn.github.com/p/intro.html
