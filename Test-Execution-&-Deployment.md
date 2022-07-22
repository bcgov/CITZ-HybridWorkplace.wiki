Original information about decisions on testing frameworks can be found in the [Architectural Design Log](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Architectural-Decision-Log#testing-framework-choice).
# Testing with Containers
Our approach to testing centred around containerized environments. This requires that the application is fully containerized in the same way it would be if it were in production. 

There are a number of benefits to this strategy:

 - There is less concern for where the application is being run because the containers should be identical across systems. 
 - Our tests don't disrupt the work of the developers if the test data happens to crash a service or corrupt items in the database because the containers are run locally and can be discarded and rebuilt at will. 
 - The tests occur much faster than if we were sending requests to a hosting server. Without a physical network, there is no network latency. 
 - It is easy to automate this test strategy during the CI/CD process.

# Frontend Testing
### Unit Tests with React-Scripts
Original proof-of-concept tests were done using React-Scripts. After initial research and testing, we found this system worked best with the React framework used by the project. 

A few unit tests were created, but as the project evolved, they became less relevant. The use of Redux for state management created challenges with rendering individual components in isolation. Tests were needed for the API more urgently at the time, so these unit tests were not developed beyond that. 

These tests may still be runnable, but the results are not significant.
### System (E2E) Tests with Puppeteer
The majority of frontend testing was through end-to-end (E2E) testing. 
After experimenting with both Puppeteer and Cypress, we found that Puppeteer was the simpler solution to work with, especially with the Keycloak authentication system used by this project. 

[Puppeteer](https://github.com/puppeteer/puppeteer) is a Node library which allows for automated control of a browser. This can be used to navigate through websites using a set of user-commands.

Test outcomes are determined by checking for DOM elements in the page after all user commands are complete. If elements are as expected, then the application passed the test.

The React-Scripts library is still in use. It contains Jest as its assertion library, which we were already familiar with from the backend testing. 
### Running the Tests Locally
Before starting, it is assumed that you have completed the following:

 - The project has been cloned from the repository
 - Docker and NodeJS are installed
 - The root .env file for the project has been created and populated
 - The production versions of all three containers are running locally

If any of these items is incomplete, follow the instructions at [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup) and [Development & Deployment](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Development-&-Deployment).

To run the tests, follow these instructions:

 1. Navigate to `app/client` in a terminal.
 2. Create and populate the .env file based on the [README](https://github.com/bcgov/CITZ-HybridWorkplace/blob/main/app/client/src/tests/README.md).
 3. Run the command `npm test`.

At this point, the tests will execute. If you set HEADLESS to false in the .env, Chromium browsers will begin to open and the tests will be visible. The test results will appear in the terminal when complete.

# Backend Testing
### Integration Testing with Jest
[Jest](https://jestjs.io/docs/api) was the primary tool in testing the functionality of the API. Tests targeted the containerized version of the API directly, sending requests directly to specified routes with test data. 

Outcomes were determined based by comparing the expected responses with the actual responses given by the API. 

To assist with sending requests to the API directly, the library [SuperTest](https://www.npmjs.com/package/supertest) was used. SuperTest allows for easy writing of axios requests.

### Running the Tests Locally
Before starting, it is assumed that you have completed the following:

 - The project has been cloned from the repository
 - Docker and NodeJS are installed
 - The root .env file for the project has been created and populated
 - The production versions of all three containers are running locally

If any of these items is incomplete, follow the instructions at [Workstation Setup](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Workstation-Setup) and [Development & Deployment](https://github.com/bcgov/CITZ-HybridWorkplace/wiki/Development-&-Deployment).

 1. Navigate to `app/server` in a terminal.
 2. Create and populate the .env file based on the [README](https://github.com/bcgov/CITZ-HybridWorkplace/blob/main/app/server/tests/README.md).
 3. Run the command `npm test`.

At this point tests should run in the terminal. As they complete, the results will print to terminal as well for inspection.

To run only a specific file, use the command `npm test [filename]`. A part of a filename will suffice.

 
e.g. `npm test edit` would run files called _editPost.test.js_ and _editProfile.test.js_.


To run only a specific test case, use the command `npm run test:regex [testName]` to search for tests that contain that "testName" in the test description.

  

e.g. `npm run test:regex delete` would run any test with the word _delete_ in its description.
# Test Deployment
Tests are deployed through GitHub Actions. When a pull request is opened or updated, it triggers the test workflow, visible [here](https://github.com/bcgov/CITZ-HybridWorkplace/blob/main/.github/workflows/run-tests-on-pr.yaml). In short, it uses a mock .env to start test containers and then runs the tests against them, very similar to how they would run in a local environment.

This workflow should hard fail if the API container fails to be healthy. This happens if it fails to start or if it fails to connect to MongoDB. The workflow soft fails and continues if any of the tests fail.

The test outcome is then saved as a JSON file as an artifact of this workflow run. It can be downloaded and reviewed if needed. Due to the velocity of this project and its limited time frame, this seemed like an appropriate setup that would not hinder development speed while still giving test feedback on a frequent basis.

Currently, only the API tests are included in the workflow. Puppeteer tests will hopefully be included before the end of the project.
# Security Tools
We reviewed a number of different security tools. The following tools are the ones that we found integrated with this project most successfully.
## CodeQL
[CodeQL](https://codeql.github.com/) is a free Static Application Security Testing (SAST) tool. It can be run on a local server, but we found the most convenient implementation is through GitHub Actions.

It is included as a workflow that can be triggered manually. When triggered, it analyzes the JavaScript files for common security vulnerabilities and populates those issues under the Security tab in GitHub. 

It has the benefits of being a free tool that is easy to implement. The only downside is that it cannot analyze the React components, which is a flaw shared with many of its competitors.
## OWASP ZAP
Some scanning with [ZAP](https://www.zaproxy.org/), a Dynamic Application Security Testing (DAST) tool, has also been completed. 

Initial results showed very low priority flags that could be investigated further. Ideally this would also be automated as a workflow in the future, with the biggest challenge coming from overcoming the Keycloak authentication system.
