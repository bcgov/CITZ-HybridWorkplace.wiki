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


## VSCode Desktop Shortcut to Repository

This is a desktop shortcut for Windows 10, that will open VSCode with the repository loaded in your file explorer.

1. Create a shortcut to VSCode.
2. Right click > properties.
3. In the target field, add a space, then within double quotes add the path to your clone of the repository.  
E.g. target field: `"C:\Users\12505\AppData\Local\Programs\Microsoft VS Code\Code.exe" "C:\Users\12505\BcGov\CITZ-HybridWorkplace"`


## VSCode Setup for ESLint, Prettier & Airbnb Style Guide

This guide is only for the **Visual Studio Code IDE**. The combination of [ESLint](https://eslint.org/docs/user-guide/getting-started), [Prettier](https://prettier.io/docs/en/index.html) and the [Airbnb Style Guide](https://airbnb.io/javascript/react/) assist in the formatting of code.

1. Select **View > Extensions** the top navigation bar of VSCode, install **ESLint** and **Prettier**.
2. Use shortcut **CTRL + ','** to open settings and search for **'Prettier'**.
3. Ensure **'Prettier: Semi'** is **selected**, **'Prettier: Tab Width'** is **2**, and **'Prettier: Use Tabs'** is **selected**.
4. Search for **'Editor: Format On Save'** and make sure it is **selected**.
5. Use shortcut **CTRL + SHIFT + P** and search **'Format Document'**, select **'Prettier'**.
6. You may need to adjust your tab or line spacing options, this can be found by opening a file and clicking on the **'Spaces**' or **'Tabs'** button in the blue bar at the bottom of the window.

That's it! The rest of the configuration is already set within the repository.


## Running The Application (Docker Setup)
TODO

## Recommended Extensions for VSCode
### TODO Tree 
#### Extension ID: `Gruntfuggly.todo-tree`
- Allows for easy navigation to TODOs and FIXMEs within code
- Highlights TODO and FIXME text

![image](https://user-images.githubusercontent.com/59429284/171043329-d4597bb9-e73d-49fe-8432-56f793e86b73.png)

### Thunder Client
#### Extension ID: `rangav.vscode-thunder-client`
- In editor HTTP requests
- Very lightweight, simple UI

![image](https://user-images.githubusercontent.com/59429284/171043869-3195715c-823d-4420-a124-240cee1cd722.png)


### Docker
#### Extension ID: `ms-azuretools.vscode-docker`
- In editor view of docker images, containers, volumes, etc.
- Allows UI viewing of docker container file structure

![image](https://user-images.githubusercontent.com/59429284/171044601-b975a2e8-49b5-4eff-b58c-d347d4dae967.png)
