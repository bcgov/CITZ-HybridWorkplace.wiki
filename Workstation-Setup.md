
## Start Here
This section will help you set up your workstation to run and work on the application.

**Download the following programs:**
1. [Git Bash](https://git-scm.com/downloads): Included with the installation of Git.
2. [Visual Studio Code](https://code.visualstudio.com/download) (VSCode) or another editor of your choice.
3. [NodeJS](https://nodejs.org/en/download/)
4. [Docker Desktop](https://www.docker.com/get-started/): Accounts are free but not required.

Create a [GitHub](https://github.com/) account if you don't already have one. 


## Git Installation
Git is a version-control system. It allows for developers to track changes and have multiple features in development at once. 

### Installation
1. Visit the Git [downloads page](https://git-scm.com/downloads).
2. Select your operating system and follow the given instructions.
3. Default settings are sufficient. No changes are needed.

See instructions on how to use Git to clone this project further down this page.


## Visual Studio Code Installation
Visual Studio Code has been the editor of choice for this project. 

There is nothing specific about it that would keep you from using other software, but all other instructions are made with VSCode in mind.

### Installation
1. From the [downloads page](https://code.visualstudio.com/download), select the installer that matches your operating system.
2. Once downloaded, start the installer and follow the instructions. There is no need to change the default installation settings.
3. After installation is complete, you are ready to start VSCode and open the folder you cloned with Git in a previous instruction.


## NodeJS Installation
This application uses NodeJS to run certain components and to manage library packages. 

It is required for any development purposes but not to run the production-only version of the Docker containers.
### Installation
1. From the [NodeJS](https://nodejs.org/en/download/) downloads page, select the download that matches your operating system. For Windows, you will most likely want the 64-bit .msi installer.
2. Once downloaded run the installer and follow the instructions. There is no need to change the default installation settings.
3. After installation, you can verify Node is on your system by using the `node -v` command. If installed correctly, it should report the version of Node installed like so: `v16.15.1`, although the version may be different.

For instructions on how to use Node with this project, see the [Development & Deployment](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Development-&-Deployment) article.

##  Docker Installation
To run this application in a containerized format, Docker needs to be available on your system.

We recommend simply installing [Docker Desktop](https://www.docker.com/products/docker-desktop/).

If you are using Linux, you may prefer to simply install a CLI version via your package manager.

### Installation

 1. From the [Docker Desktop](https://www.docker.com/products/docker-desktop/) site, select the installer that matches your operating system (Windows, Mac, or Linux), and start the installer.
 2. Follow the instructions provided by the installer. If you're using Windows, opt to use the **WSL 2** backend instead of Hyper-V when given the option.
 3. (Windows) If you do not have WSL 2 installed, follow [these instructions](https://docs.microsoft.com/en-us/windows/wsl/install) from Microsoft.
 4. After the installation is complete, it is recommended to restart your computer.
 5. Before running Docker commands, start Docker Desktop.

Related commands for starting this application with Docker can be found on the [Development & Deployment](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Development-&-Deployment) article and the [Useful Commands for Deployment](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Useful-Commands-for-Development) article.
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
