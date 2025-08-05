

# Basic GitHub Tutorial - By Bruno Rodrigues

GitHub is a platform for hosting and collaborating on code using Git, a version control system. Here’s a simple guide to get you started:

## 1. What is GitHub?

- GitHub is a website where you can store your code, track changes, and collaborate with others.
- It uses Git, which allows you to manage different versions of your files.

## 2. Creating a GitHub Account

1. Go to [github.com](https://github.com).
2. Click "Sign up" and follow the instructions.

## 3. Installing Git

- Download Git from [git-scm.com](https://git-scm.com/downloads) and install it on your computer.

## 4. Basic Git Commands

- `git init`: Initialize a new Git repository.
- `git clone <url>`: Download a repository from GitHub.
- `git status`: Check the status of your files.
- `git add <file>`: Stage changes for commit.
- `git commit -m "message"`: Save your changes with a message.
- `git push`: Upload your changes to GitHub.
- `git pull`: Download changes from GitHub.

## 5. Creating a New Repository

1. Click the "+" icon in the top right of GitHub and select "New repository".
2. Name your repository and click "Create repository".

## 6. Connecting Your Local Project to GitHub

```bash
git init
git remote add origin https://github.com/yourusername/your-repo.git
git add .
git commit -m "Initial commit"
git push -u origin master
```

## 7. Collaborating with Others

- To contribute to someone else’s project, fork the repository, make changes, and submit a pull request.
- Review and discuss changes in pull requests before merging.

## 8. Useful Resources

- [GitHub Docs](https://docs.github.com/)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)

