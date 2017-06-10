This will be a very short wiki, containing simple notes and articles to useful information on nginx, git, and django.

* [SO article on how to close git branches](https://stackoverflow.com/questions/8614112/how-to-close-off-a-git-branch)
* [SO article on undoing a git commit](https://stackoverflow.com/questions/2389361/undo-a-git-merge-that-hasnt-been-pushed-yet) (tl;dr run `git reset --hard HEAD~1`)
* Breaking my own rules, but `m4` is a wonderful utility for all sorts of hackish things. [documentation](https://www.gnu.org/software/m4/manual/m4.html)
* [Closing issues with commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/)
* [Explanation of GitHub with Diagrams](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

## Cloning a GitHub to a local Git Repository
1. Create clone
   * `git clone https://github.com/Jeffrey-P-McAteer/gusty_nginx.git`
2. Examine what you cloned.
     ```
     $ ls
     0UMW		…otherFiles…		gusty_nginx
     $ cd gusty_nginx
     $ git remote -v
     origin	https://github.com/Jeffrey-P-McAteer/gusty_nginx.git (fetch)
     origin	https://github.com/Jeffrey-P-McAteer/gusty_nginx.git (push)
     $ ls
     Dockerfile		gusty-django.conf	nginx.conf
     README.md		makefile
    ```
## Examine information about remote, e.g., branches

    ```
    $ git remote show origin
    * remote origin
      Fetch URL: https://github.com/Jeffrey-P-McAteer/gusty_nginx.git
      Push  URL: https://github.com/Jeffrey-P-McAteer/gusty_nginx.git
      HEAD branch: master
      Remote branches:
        django_install_script tracked
        master                tracked
      Local branch configured for 'git pull':
        master merges with remote master
      Local ref configured for 'git push':
        master pushes to master (up to date)
     ```
## How to close an issue with a merge
1. Switch to the branch you wish to merge TO
    * `git checkout master`
2. Run the merge with a commit message containing a keyword and an issue number
    * `git merge READMEUpdate -m 'This merge close #2'`
3. Don't forget to push the update to github so it can close the issue!
    * `git push`
4. Clean up github by deleting the remote branch
    * `git push origin --delete READMEUpdate`
5. Optionally remove the local branch
    * `git branch -D READMEUpdate`

