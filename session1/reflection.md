\# Session 1 Reflection



Method: I used the Git command line (Git Bash).



\## Q1. Why is a commit history useful when maintaining software?



A commit history shows what changed, who changed it, when and why. For example, if a teammate found that their .log files were never being uploaded, I could run git log and find my commit "Add .gitignore" (8b3f15c). Looking at that commit would show that the \*.log rule caused it. I could then fix or undo that one change without touching my other commits. Without the history, I would have to search through every file and guess.



\## Q2. What is the difference between Git and GitHub?



Git is the version control program that runs on my computer, while GitHub is an online service that hosts Git repositories. I created scm-lab-evidence with Git and made four commits before it existed on GitHub. I only needed GitHub when I wanted to publish it with git push. In the Introduction to GitHub exercise, I worked in the browser and used a pull request, which is a GitHub feature and not part of Git itself.



\## Q3. What risk does using a branch and pull request reduce?



It reduces the risk of unfinished or incorrect work going straight into main, which everyone relies on. On a branch, I can make mistakes without affecting the main version. The pull request then shows exactly what changed, so others can review and discuss it before it is merged. It also leaves a record of when the change was accepted.



\## Q4. Which commands changed only my computer, and which changed GitHub?



git init, git add, git commit, git switch, git merge and git restore changed only my computer. git push was the only command that changed GitHub, because it uploaded my commits. git clone and git pull downloaded data from GitHub but only changed files on my computer. Commands such as git status, git log and git diff only displayed information and changed nothing.



\## Concept table



| Term | Definition |

|---|---|

| Repository | A project folder containing all its files, plus the full history of every change made to them |

| Working tree | The files you currently see and edit in your project folder |

| Staging area | A "waiting room" that holds the changes you have chosen for the next commit |

| Commit | A saved snapshot of the project, recorded with a message, author and date |

| Branch | A separate line of commits, used to work on something without affecting other branches |

| Merge | Combining the work from one branch into the branch you are currently on |

| Remote | A bookmark that points to another copy of the repository on a server, such as origin on GitHub |

| Push / Pull / Clone | Push uploads commits to a remote, pull downloads and merges new commits, and clone copies a remote repository for the first time |

