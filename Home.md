This will be a very short wiki, containing simple notes and articles to useful information on nginx, git, and django.

* [SO article on how to close git branches](https://stackoverflow.com/questions/8614112/how-to-close-off-a-git-branch)
* [SO article on undoing a git commit](https://stackoverflow.com/questions/2389361/undo-a-git-merge-that-hasnt-been-pushed-yet) (tl;dr run `git reset --hard HEAD~1`)
* Breaking my own rules, but `m4` is a wonderful utility for all sorts of hackish things. [documentation](https://www.gnu.org/software/m4/manual/m4.html)
* [Closing issues with commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/)
* [Explanation of GitHub with Diagrams](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
* [Explanation of Tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging)

## User Name, email
1. Examine my user name and user email
   ```
   $ git config --global user.name
   your name
   $ git config --global user.email
   your email
   ```
2. Change my user email
   * `$ git config --global user.email "newName@mail.com"`

## Cloning a GitHub to a local Git Repository
1. Create clone
   * `$ git clone https://github.com/Jeffrey-P-McAteer/gusty_nginx.git`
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
## How to create a tag
1. Git allows your to tag specific points as being important - like V1.0.  No tags shown as follows
   * `$ git tag`
2. Examine the checksums of the commits.
   ```
   $ git log --pretty=oneline
   0ef282c966bee968fa1389ac28c3817855c99455 Added django admin setup
   0b8543f3ca0d6affa6baeb64ba4aee0037abdda5 Switched to Amazon Linux & added Django site
   256298c6595d7429b11c94eb726083a918d8954e Added example of multiple servers w/ different fqdns
   9be0563fe314fd219d9b1fb37890bf65bf01942d Created site_a and _b, copied default nginx configuration in
   551a5056187a3607430f38ff6163053da187a53d Initial files
   ```
3. Tag a specific commit using its checksum. 0ef282 is start of a checksum.
   ```
   $ git tag -a v1.0 0ef282
   $ git tag
   v1.0
   ```
4. Push tag to GitHub.
   ```
   $ git push origin v1.0
   Counting objects: 1, done.
   Writing objects: 100% (1/1), 204 bytes | 0 bytes/s, done.
   Total 1 (delta 0), reused 0 (delta 0)
   To https://github.com/Jeffrey-P-McAteer/gusty_nginx.git
    * [new tag]         v1.0 -> v1.0
   ```
5. Examine tagged release
   * `$ git show v1.0`
## How to Checkout a Tag
1. You can’t really check out a tag in Git, since they can’t be moved around. If you want to put a version of your repository in your working directory that looks like a specific tag, you can create a new branch at a specific tag with 
   * `git checkout -b [branchname] [tagname]:`
   * `$ git checkout -b version2 v2.0.0`
   * Of course if you do this and do a commit, your version2 branch will be slightly different than your v2.0.0 tag since it will move forward with your new changes, so do be careful.

## How to close an issue with a merge
1. Switch to the branch you wish to merge TO
    * `$ git checkout master`
2. Run the merge with a commit message containing a keyword and an issue number
    * `$ git merge READMEUpdate -m 'This merge close #2'`
3. Don't forget to push the update to github so it can close the issue!
    * `$ git push`
4. Clean up github by deleting the remote branch
    * `$ git push origin --delete READMEUpdate`
5. Optionally remove the local branch
    * `$ git branch -D READMEUpdate`

