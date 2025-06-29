<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Connect a GitHub Repo with AWS

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-github)

**Author:** Nithyasri Aleti  
**Email:** anreddy137@gmail.com

---

## Connect a GitHub Repo with AWS

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_dd9d254e)

---

## Introducing Today's Project!

Today, I’ll be setting up Git and connecting my web app project to a GitHub repository. This involves initializing Git in my project folder and linking it to a remote repository on GitHub. As I make changes to my web app code, I’ll be able to track those changes and push them to GitHub, keeping my project organized and backed up online. I’ll also create a README file to clearly explain what my project is about, making it easier for others to understand and collaborate.

### Key tools and concepts

Services I used were AWS EC2, VS Code with Remote SSH, Git, and GitHub. Key concepts I learnt include how to launch and connect to a cloud-based virtual server, install and use development tools in a remote environment, initialize a local Git repository, connect it to a GitHub repo, and manage code changes through commits and pushes. I also learned the importance of version control, secure authentication using tokens, and how to create a professional README file to document and present my project effectively.

### Project reflection

This project took me approximately 3 to 4 hours to complete. The most challenging part was troubleshooting the Git authentication issue, especially understanding why my password didn’t work and setting up the personal access token correctly. It was most rewarding to see my web app files successfully pushed to GitHub and displayed along with a clean, informative README, which made the entire setup feel real and professional.

I did this project today to strengthen my understanding of cloud-based development and version control as part of my DevOps learning journey. I wanted hands-on experience setting up a web app on an EC2 instance, integrating it with GitHub, and managing code updates from a remote environment. Yes, this project definitely met my goals—it gave me practical exposure to essential tools like Git, GitHub, and EC2, and helped me build confidence in managing a development workflow in the cloud.

This project is part two of a series of devops project where i am building a CI/CD pipeline ! i will be working on the next project soon.

---

## Git and GitHub

Git is a version control system that helps track changes in code, collaborate with others, and manage different versions of a project efficiently. I installed Git using the commands sudo dnf update -y to update existing packages, and sudo dnf install git -y to install Git on my EC2 instance.

GitHub is a cloud-based platform that uses Git to store, manage, and track changes in code repositories. I'm using GitHub in this project to safely back up my web app code, track its version history, and make collaboration easier. It also helps me organize my work and share it with others in a clean, accessible way—even though my code is already on EC2, GitHub gives me more control and visibility over my development process.

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_efaadbf7)

---

## My local repository

A Git repository is a storage space where all the files, folders, and version history of a project are kept. It tracks every change made to the project using Git, making it easy to manage updates, revert to earlier versions, and collaborate with others. When hosted on a platform like GitHub, a Git repository also becomes accessible from anywhere and can be shared publicly or privately depending on the project's needs.

git init is a command that initializes a new local Git repository in the current directory. It sets up the necessary files and structure so Git can start tracking changes in the project. I ran git init in the nextwork-web-project folder to begin version controlling my web app code from the EC2 instance.

After running git init, the response from the terminal was that a new Git repository was initialized. A branch in Git is a lightweight, movable pointer to a specific commit in your project’s history. It allows you to work on new features or experiments without affecting the main codebase. By default, Git creates a branch called master or main, which is typically where the stable version of your project lives.

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_7bf21bae)

---

## To push local changes to GitHub, I ran three commands

### git add

The first command I ran was git remote add origin [GitHub repo link] tells Git where your remote repository is located. You're linking your local project to the GitHub repository by giving it a name (origin) and a URL. This makes it easy to push changes without typing the full URL every time.

### git commit

The second command I ran was git commit -m "Updated index.jsp with new content". Using -m means I'm adding a commit message directly in the command line, which describes what changes were made. This message helps keep track of the purpose of each commit in the project's version history, making it easier to review or roll back changes later.

### git push

The third command i ran was git push -u origin master that sends your committed changes from your local repository to the remote repository on GitHub. The -u flag sets the upstream tracking so that future pushes can be done with just git push — Git will remember the destination.

---

## Authentication

When I commit changes to GitHub, Git asks for my credentials because it needs to verify that I have permission to push updates to the remote repository. This authentication step ensures that only authorized users can make changes. Since GitHub no longer accepts passwords for security reasons, I need to use a personal access token instead of a regular password to complete the login securely.

### Local Git identity

Git needs my name and email because it uses this information to record who made each change in the project's history. This helps keep track of contributions, making it easier to review changes, collaborate with others, and maintain clear version logs in the repository.

Running git log showed me that Git keeps a detailed history of all the commits made to the project. It displayed the commit IDs, author name and email, dates of the commits, and the messages I wrote when saving each change. This helps track what changes were made, when they were made, and by whom.

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_9a27ee3b)

---

## GitHub tokens

GitHub authentication failed when I entered my password because GitHub has disabled password authentication for Git operations over HTTPS. Instead, it now requires a personal access token for increased security, as tokens are more secure and less vulnerable to being intercepted online.

A GitHub token is a secure, unique string of characters that acts like a password but is safer to use for authenticating Git operations over HTTPS. I'm using one in this project because GitHub no longer accepts regular passwords for pushing code from local repositories. The token ensures a secure connection between my EC2 instance and my GitHub repository, allowing me to push updates without running into authentication errors.

I could set up a GitHub token by going to my GitHub account settings, selecting Developer settings, then choosing Personal access tokens and clicking on Generate new token (classic). I gave the token a descriptive note, set the expiration to 7 days, selected the repo scope for repository access, and then generated the token. After that, I copied the token immediately since it won’t be shown again once I leave the page.

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_fa11169d)

---

## Making changes again

I wanted to see Git working in action, so I updated the index.jsp file in the nextwork-web-project. I added a new line below the existing text to test if the changes would reflect in my GitHub repository. I couldn't see the changes in my GitHub repo initially because saving the file only updates the local version. I had to commit and push the changes to send them to GitHub. Once I did that—and re-entered my GitHub username and token since HTTPS doesn’t store credentials by default—the changes appeared in the repository.

I finally saw the changes in my GitHub repo after staging the updated file with git add ., committing the changes using git commit -m "Add new line to index.jsp", and then pushing them to GitHub with git push. I also had to re-enter my GitHub username and personal access token since the connection uses HTTPS, which doesn’t store credentials by default. Once the push was successful, the updated index.jsp file appeared in my GitHub repository.

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_6becb2bc)

---

## Setting up a READMe file

As a finishing touch to my GitHub repository, I added a README file, which is a document that explains what my project is about, how to set it up, and how others can use or contribute to it. I added a README file by running the touch README.md command in my EC2 terminal, which created a new blank Markdown file where I can write and format my project documentation.

My README is written in Markdown because it's a simple and widely used language for formatting text, especially on platforms like GitHub. Special characters can help you format text in Markdown, such as # for headings, ** for bold text, - for bullet points, and [text](link) for hyperlinks. This makes the README easy to read and visually organized without needing complex tools or formatting software.

My README file has 6 sections that outline the structure and purpose of my project. It starts with an Introduction, which explains what the project is about and how it fits into Java web development and AWS CI/CD. Then it covers the Technologies used, such as EC2, Maven, GitHub, and upcoming tools like AWS CodeBuild and CodeDeploy. The Setup section provides clear instructions on how to clone the repository and run the project locally. A Table of Contents is included to make navigation easier. The Contact section shares my name and email in case anyone wants to reach out or collaborate. Finally, the Conclusion wraps up the project and acknowledges NextWork for their support and guidance throughout this DevOps challenge.

![Image](http://learn.nextwork.org/thoughtful_navy_swift_korimako/uploads/aws-devops-github_c94976902)

---

---
