## Testing: <br>
### Backend: <br>
Backend test are performed using three different test models: 
- Unit tests using JUnit 5. 
- Integration tests using a test H2 database. 
- Mock testing with MockMvc.

In our app the unit tests are performed on the model classes with directly mapped to the database tables. <br>
The integration tests are performed on the service classes which tests the underlying layers and connects to a H2 database that resets on each test. <br>
The mock tests are performed on the Controllers and therefore mock the service classes so that the endpoints can be tested separately. 

This provides wide coverage throughout classes:
![Screenshot_2023-05-08_at_17.18.09](uploads/6b4e00ed27e00579e65f33007a6dafdf/Screenshot_2023-05-08_at_17.18.09.png)

![Screenshot_2023-05-08_at_17.19.02](uploads/d355c5561936d75ed0e90060e399fd23/Screenshot_2023-05-08_at_17.19.02.png)

#### Run backend tests:
1. Navigate to the `backend` directory

```
cd backend
```
2. Run tests 

```
./mvnw clean test
```

### Frontend: <br>
Frontend test are performed using two different test models: 
- Unit tests using Vitest
- E2E test using cypress

In out app the frontend unit test are testing the basic functionalities of the dpecific components. This can be functionalities such as button click, correct input expected or database mocking and testing api calls. The e2e test are used to further test the functionalites of the specific page.

This provides wide coverage throughout classes:
![image](uploads/2f50d913771b3b67211e1222cc31ee3a/image.png)

#### Run Frontend tests:
1. Navigate to the `frontend` directory

2. Run tests 

```
npm run test:unit
```
3. Run e2e tests:

```
npm run test:e2e
```

4. run vitest with coverage:

```
vitest --coverage
```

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
<br>
The javadoc is also deployed to gitlab pages on merge to development using this pipline code block: <br>

```yaml
pages:
  stage: deploy
  script:
  - mkdir .public
  - cp -r javadoc/* .public
  - mv .public public
  artifacts:
    paths:
    - public
  only:
  - development
```