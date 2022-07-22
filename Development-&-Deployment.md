# OpenShift Deployment
Follow the 2022 Capstone group's deployment to the BC Government PaaS platform based on the RHEL OpenShift strategy.  
[How to Build and Deploy on Openshift](https://github.com/bcgov/citz-dst-capstone-2021/tree/main/openshift). Refer to the [challenges](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Challenges#issue----how-to-learn-and-onboard-to-the-bcgov-paas-openshift-platform) page for more info.

## OpenShift Provisioning
Follow the request steps on the  BCDevExchange lab website [here](https://developer.gov.bc.ca/Getting-Started-on-the-DevOps-Platform/How-to-Request-a-New-OpenShift-Project).


# Local Development Deployment
## Traditional (Non-Containerized)
These instructions are for a non-containerized version of the development environment. 
They can be highly dependent on your system.

1. Follow instructions from [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup) to ensure that you have Git, NodeJS, and VSCode installed. 
2. Make sure you have at least 1.2GB to install the application and all its dependencies.
3. Clone the main branch to your local computer using `git clone`. See [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup).
4. Install [MongoDB](https://www.mongodb.com/try/download/community ) onto your local computer.  
5. Create and populate the .env file using the .env-template. 
 Instructions can be found in the [README file](https://github.com/bcgov/CITZ-HybridWorkplace/blob/main/README.md).

Once all the previous steps are complete, you can start the application with the following instructions: 

### Backend
 
 1. From the project's root directory, navigate to the server directory in your terminal: 
 `cd app/server`
 
 2. Install all the server-side dependencies: 
 `npm install`      
 
 3. Wait for the dependencies to install then start the server: 
 `node index.js`

### Frontend

1. Open another terminal in the CITZ-HybridWorkplace repository root. 

2. Navigate to the client directory:
`cd app/client`
  
3. Install client-side dependencies:
  `npm install`  
  
4. Start running the client: 
`npm start-pc` for Windows
`npm start-mac` for Mac or Linux  
  
6. Open up a **Chrome** Browser to [http://localhost:8080](http://localhost:8080).
The website should now be running on this port.  

To debug Redux, a Google Chrome extension has been added to the `store.js` file. To run on browsers that are not Google Chrome, comment out line 36 of the `store.js` file.  

### Developer Dependencies
There is an additional set of packages installed from the root directory for development purposes. They include items such as ESLint and Prettier, both of which are used to maintain code style and best practices. They are technically optional but recommended.
1. Open a terminal in the CITZ-HybridWorkplace repository root.
2. Assuming NodeJS is installed, install the dependencies:
`npm install`

## Containerized Development (Docker)
This option will build the development environment captured within Docker containers. 

The process should be system-agnostic. 

1. Follow instructions from [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup) to ensure that you have Git, Docker Desktop, and VSCode installed. NodeJS is also needed if you require Developer Dependencies.
2. Make sure you have at least 1.2GB to install the application and all its dependencies.
3. Clone the main branch to your local computer using `git clone`. See [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup).

### Frontend & Backend
1. Open a terminal in the CITZ-HybridWorkplace repository root. 
2. Run this Docker command:
`docker-compose --profile dev up --build`
3. Wait for Frontend, Backend (API), and MongoDB to report back in the terminal.
4. In your browser, visit [http://localhost:8080](http://localhost:8080).

Changes can be made to files without having to restart the containers. They should update when detecting changes (on file save). This update may take a few seconds. 

If adding new dependencies, use NodeJS to install locally and then rebuild the containers.

If you have NodeJS installed, you can used the command `npm run dev` as well.

### Developer Dependencies
See the Developer Dependencies section in the Traditional deployment scenario above.

## Production-like (Docker)
This is a second containerized option for local deployment. It builds images that are identical to those deployed on OpenShift.
These containers are not designed for development.

1. Follow instructions from [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup) to ensure that you have Git and Docker Desktop installed. 
2. Make sure you have at least 1.2GB to install the application and all its dependencies.
3. Clone the main branch to your local computer using `git clone`. See [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup).

### Frontend & Backend
1. Open a terminal in the CITZ-HybridWorkplace repository root. 
2. Run this Docker command:
`docker-compose --profile prod up --build`
3. Wait for Frontend, Backend (API), and MongoDB to report back in the terminal.
4. In your browser, visit [http://localhost:8080](http://localhost:8080).

If you have NodeJS installed, you can used the command `npm run prod` as well.

# Deployment Process
TODO: Explain pipeline for deployment to dev, test, prod.

# Swagger

To access the Swagger API for this application, run the application in any of the three ways provided and then navigate to [http://localhost:5000/api-docs](http://localhost:5000/api-docs).
