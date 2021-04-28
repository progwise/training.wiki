# Markdown

md = markdown 

https://www.markdownguide.org/basic-syntax/

# Node & npm

https://docs.npmjs.com/

## node 

node = nodejs is a javascript environment without internet browser like Chrome, Edge, Firefox, Safari

## npm

npm = node package manager to maintain your npm based project/library/app - start with
npm init generates a basic package.json which defines the new package (=app, lib, frontend)
    
```
mkdir exercise
npm init
```
You could start with this for any javascript/typescript application but there are starters, e.g. create-react-app which will prepare more.

## npx

npx = npm which can execute scripts directly from the internet - the package you run needs no install before you execute

```
mkdir my-new-app
cd my-new-app
npx create-react-app my-first-app
```
...you just created a new package.json which defines a new npm package which will become your new application

# git

Important terms

* **repository**
  * some local folder that has a .git hidden folder
  * ```git init``` creates this folder
  * includes all sub-folders
* **change**
  * new line
  * deleted line
  * new file
  * deleted file
* **view the status**
  * check what changes in your current local repo
  * ...are staged
  * ...are not staged
  * ```git status```
* **stage changes**
  * ```git add``` stages one or many changes
  * it is not in the change history but prepared to become a change in the history
  * you cannot add a change that is not staged
  * e.g. ```git add -A``` stages all changes in the current repo
  * e.g. ```git add -p``` asks if you want to stage for each change you did
* **commit changes**
  * add the staged changes into the repository
  * commit message & author
  * identified with a hash code
  * ```git commit -m 'describe your changes'
  * adds all staged changes to become a new history entry in you local git repo
* branch
* create and work within a branch
* remote vs. local
* pull changes
* push changes
* merge changes
* rebase a branch


https://education.github.com/git-cheat-sheet-education.pdf

.gitignore file ignores files to add

```
git clone
git status
git pull
git push
git branch
git checkout
git remote
git rebase
git merge

git log
....
```

Normal workflow can be

```
git clone https git@github.com:progwise/training.git
cd training
git checkout -b 'feature-branch-name'
vim README.md
# working with you editor, create files, ...
git status # showing your changes
git add -p # (or -A or whatever git add) - these files are staged for change
git commit -m 'describe your changes'
git push # push it to the cloud, e.g. to github.com

