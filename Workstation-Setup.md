## Start Here
This section will help you set up your workstation to run and work on the application.

**Download the following programs:**
1. **Git Bash** within the Git Installer from [download links here](https://git-scm.com/downloads).
2. **Docker Desktop** (Create and select free account) from [download link here](https://www.docker.com/get-started/).

Create a [GitHub](https://github.com/) account if you don't already have one. 

## Cloning the GitHub Repo
[Find the original GitHub documentation here.](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
1. In the GitHub Repo, click on the green **'Code'** button and **copy the SSH URL**
2. Open **Git Bash**
3. Create and/or change into a new directory where you want the repository
4. **Clone the repo** using `git clone <url>` where <url> is replace with the copied URL from step 1

## Setting Up an SSH Connection to the GitHub Repo
[Find the original GitHub documentation here.](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

1. Open **Git Bash**
2. Change into the **.ssh directory** using
`cd .ssh`
3. Generate a **new SSH key** using
`ssh-keygen -t ed25519 -C "your_email@example.com"`
4. You can **skip the next three prompts** by hitting **'ENTER'**
If you have an existing key using the 'id_ed25519' name, you will have to create a new path at the first prompt. An example of the prompt and a new path to set are as follows 
`Enter file in which to save the key (/c/Users/12505/.ssh/id_ed25519): C:/Users/12505/.ssh/bcgov`
5. Ensure the ssh-agent is running using
`eval "$(ssh-agent -s)"` The response should be similar to `Agent pid 59566`
6. Add your SSH **private key to the ssh-agent** using `ssh-add ~/.ssh/id_ed25519` This will be different if you gave the key a different name.
7. **Copy the public key** to clipboard using `clip < id_ed25519.pub`
8. In your **GitHub account settings**, open the **'SSH and GPG keys'** tab and add a **'New SSH Key'**
9. **Paste your public key** that you just copied to clipboard, title the key, and click **'Add New Key'**

## Running The Application (Docker Setup)
TODO
