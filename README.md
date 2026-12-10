Git Workflow Interview Test

Machine Test – Week 4 (Day 23): Git Commit Workflow, Git Tags & Undo Operations

	
Student Name	Ajosh Varghese
Batch Name	09:15 - 10:15
Machine Test Title	Git Commit Workflow, Git Tags & Undo Operations
Repository	git-workflow-interview-test


Part A – Completed Tasks

Task	Description	Commands Used
1	Create repository	mkdir git-workflow-interview-test, cd git-workflow-interview-test, git init -b main
2	Create files	README.md, app.js, .gitignore created with echo and printf
3	Configure .gitignore	Ignored node_modules/, .env, logs/, dist/; verified with git status
4	Commit workflow	git add ., git commit -m "Initial project setup", git log --oneline
5	Professional commit message	Modified app.js, then git commit -m "Add server start message to app.js"
6	Git tag	git tag -a v1.0 -m "First stable release", git tag, git show v1.0
7	Git restore	Modified README.md, then git restore README.md
8	Unstage changes	git add app.js, git restore --staged app.js, git status
9	Soft reset	git reset --soft HEAD~1 (commit removed, changes staged)
10	Mixed reset	git reset HEAD~1 (commit removed, changes unstaged but preserved)
11	Hard reset	git reset --hard HEAD~1 (commit removed, staging cleared, files restored)


Part A - Screenshots

![Task1](../git-init.png)

![Task2](../gitignore.png)

![Task3](../task3.png) 

![Task4](../Task4.png) 

![Task5](../Task5.png) 

![Task6](../Task6.png) 

![Task7](../Task7.png) 

![Task8](../Task8.png) 

![Task9](../Task9.png) 

![Task10](../Task10.png) 

![Task11](../Task11.png)


Part B – Interview Question Answers

1. Explain the Git Commit Workflow.

It is the steps to save your work in Git:

Working directory: you create or edit files.
Staging area: you choose what to save with git add.
Repository: you save a snapshot with git commit -m "message".
Remote (optional): you upload it to GitHub with git push.

Flow: edit → git add → git commit → git push.

2. What is the purpose of .gitignore?

It tells Git which files and folders to ignore, so they are never tracked or committed. Examples are node_modules/, .env, logs/ and dist/.

3. Why should .env files not be committed?

They contain secrets like passwords, API keys, and database details. If you push them to GitHub, other people can see and misuse them. Even if you delete the file later, the secret stays in the Git history.

4. What is the difference between Tracked and Untracked files?
Tracked: Git already knows the file (it was added or committed before). Git watches it for changes.
Untracked: a new file that Git has not seen yet. It shows in red in git status until you run git add.
5. Why are meaningful commit messages important?

They tell the team what was changed and why. They make the history easy to read, help in finding bugs, and make it easy to undo the right commit. "Add login validation" is useful, but "changes" or "fix" tells nothing.

6. What is a Git Tag?

A tag is a fixed name given to a specific commit, usually to mark a release like v1.0. Unlike a branch, it does not move.

7. Difference between Lightweight Tag and Release Version?
Lightweight tag: just a simple name pointing to a commit, with no extra information. Command: git tag v1.0.
Release version: the actual version of the software shown to users (like v1.0). It is usually marked with an annotated tag, which also stores the author, date, and a message: git tag -a v1.0 -m "First release".

A tag is the Git tool, and a release version is the purpose it is used for.

8. What does git restore do?

It throws away changes in a file and brings it back to the last committed version. Example: git restore README.md. The changes are lost permanently.

9. Difference between git restore and git reset?
git restore works on files. It undoes changes in the working directory or removes a file from staging.
git reset works on commits. It moves the branch back to an earlier commit.
10. What does git restore --staged do?

It removes a file from the staging area (it unstages it), but the changes stay in the file. It is the opposite of git add. Example: git restore --staged app.js.

11. What is Soft Reset?

git reset --soft HEAD~1 removes the last commit, but keeps the changes staged. You can commit again right away.

12. What is Mixed Reset?

git reset HEAD~1 (the default) removes the last commit and unstages the changes, but the changes stay in your files. You have to git add again.

13. What is Hard Reset?

git reset --hard HEAD~1 removes the last commit and deletes the changes from both the staging area and the files. Everything goes back to the earlier commit.

14. Which reset type is safest and why?

Soft reset is the safest. It removes only the commit. Your changes stay staged, so nothing is lost and you can commit again.

15. When should Hard Reset be avoided?

When you have uncommitted work you want to keep, because it is deleted permanently. Also avoid it on commits already pushed to GitHub and shared with the team, since it can break their history.

16. What happens to the staging area after Mixed Reset?

It is cleared. The changes move back to the working directory as unstaged (red in git status).

17. What command displays commit history in one line?

git log --oneline

18. How do you view all tags in a repository?

git tag

19. How do you inspect a specific tag?

git show v1.0 shows the tag details (tagger, date, message) and the commit it points to.

20. Explain a real-world scenario where Git Tags are useful.

A team releases version 1.0 of an app and tags it v1.0. Later they release v2.0, but a customer reports a bug in the old version. The developer can go back to exactly that code with git checkout v1.0, fix the bug, and release v1.0.1. Tags are also used in CI/CD pipelines: pushing a tag like v1.0 can automatically build and deploy the release.

Summary

This test covered the Git commit workflow, .gitignore, tags, and the three ways to undo work: restore, reset (soft, mixed, hard), and unstaging.