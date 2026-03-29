# Git – Complete Guide


## INTRODUCTION 

##  What is Git?

Git is a **Distributed Version Control System (DVCS)** used to track changes in source code during software development. It allows multiple developers to work on the same project without overwriting each other’s work.

**Git helps you:**

* Track file changes
* Collaborate with teams
* Maintain version history
* Roll back to previous versions
* Work offline

---

##  Why Git is Important?

* Keeps a complete history of changes
* Helps in team collaboration
* Prevents code loss
* Supports branching and merging
* Widely used in DevOps & Cloud projects

---

##  Git Areas (Git Architecture)

Git has **three main areas** where files live:

### 1️. Working Directory (Working Tree)

* This is your **local project folder**
* Where you create, edit, or delete files
* Files here are **not tracked** by Git unless added

 Example:
You edit `index.html` but haven’t saved it to Git yet.

---

### 2️. Staging Area (Index)

* Acts as a **middle layer** between working directory and repository
* Used to prepare files before committing
* You choose **which changes** go into the next commit

 Example:
You add `index.html` to staging but leave `style.css` unstaged.

---

### 3️. Local Repository (Commit area)

* Stores all **committed snapshots**
* Contains full history of the project
* Located inside `.git` folder

 Example:
After commit, your changes are safely stored here.

---

##  Git File States (Stages)

Each file in Git goes through different stages:

### 1️. Untracked

* File exists in working directory
* Git does not know about it yet

 Command:

```bash
git status
```

---

### 2️. Tracked

Once Git starts tracking a file, it can be:

####  Modified

* File is changed but not staged

####  Staged

* File is added to staging area
* Ready to be committed

####  Committed

* File is saved permanently in repository

---

##  Git Workflow (Simple Flow)

```text
Working Directory → Staging Area → Local Repository
```

1. Modify files
2. Add to staging
3. Commit changes

---

##  Git Commands (Detailed Explanation)

###  git init

Initializes a new Git repository

```bash
git init
```

---

###  git status

Shows current state of files

```bash
git status
```

---

###  git add

Adds files to staging area

```bash
git add filename
git add .
```

---

###  git commit

Saves staged changes to repository

```bash
git commit -m "msg"
```

---



###  git branch

Manages branches

```bash
git branch
git branch new-branch
```

---

###  git checkout

Switch branches

```bash
git checkout branch-name
```

---

###  git merge

Merge branches

```bash
git merge branch-name
```

---

##  Branching Concept

* Branch = independent line of development
* `main` is default branch
* Helps develop features safely

---

##  Git vs GitHub

| Git                  | GitHub                |
| -------------------- | --------------------- |
| Version control tool | Code hosting platform |
| Works locally        | Works online          |
| CLI based            | GUI + Web             |

---



##  Conclusion

Git is a powerful tool for version control and collaboration. Understanding Git areas, stages, and commands is essential for **DevOps, Cloud, and Software Development**. By understanding Git areas such as the Working Directory, Staging Area, and Local Repository, you gain full control over how and when your changes are saved. Knowing the different file stages—Untracked, Modified, Staged, and Committed—allows you to manage your workflow efficiently and avoid common mistakes.Mastering Git commands and concepts builds a strong foundation for working with platforms like GitHub, GitLab, and Bitbucket, and is a must-have skill for roles such as Software Developer, Cloud Engineer, and DevOps Engineer. With consistent practice and proper usage, Git becomes not just a tool, but a powerful habit that improves code quality, teamwork, and project reliability.

---

