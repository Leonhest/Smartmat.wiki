## Testing: <br>
### Backend: <br>
### Frontend: <br>

## CI: <br>

This is the code block that represents the continuous integration run on each pipline at merge and push: <br>
```yaml
image: maven:eclipse-temurin
stages:
  - build
  - test
  - deploy

build-backend-job:
  stage: build
  script:
    - cd backend
    - mvn install -B -DskipTests # Skip tests during build phase

build-frontend-job:
  image: node:16
  stage: build
  script:
    - cd frontend
    - npm install
    - npm run build

unit-test-backend-job:
  stage: test
  script:
   - cd backend
   - mvn clean test

unit-test-frontend-job:
  image: node:16
  stage: test
  script:
    - cd frontend
    - npm install
    - npm run test:unit


e2e-test-frontend-job:
  image: cypress/base:16.13.0 # Use the Cypress base image with Node 16.13.0
  stage: test
  script:
    - cd frontend
    - npm install
    - npx vite --port 5173 & # Add the --root option here
    - sleep 10
    - npx cypress run --e2e

``` 

This block both builds and tests the backend and frontend part of the application through compilation, unit-tests, integration tests and end-to-end tests