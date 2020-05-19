## Table of contents
 
<table>
  <thead>
    <tr>
      <th><a href="#Unit-Tests">Unit Tests</a></th>
      <th><a href="#Integration-Tests">Integration Tests</a></th>
      <th><a href="#End-to-End-Tests">End to End Tests</a></th>
   </tr>
  </thead>
</table>


## Unit Tests

## Integration Tests

Integration tests code coverage available [here](https://test-coverage.netlify.app/ "test coverage")

Integration tests report available [here](https://tests-report.netlify.app/ "integration tests report")

### Prerequisites & Tools

Node.js running endpoints are the prereqs and here are some tools we used:

- **Mocha**

**`npm install mocha --save-dev`**

**Mocha** is a JavaScript test framework that runs in the browser and on Node.js. One of the major features of Mocha is its ability to make asynchronous testing simple and fun, allowing for flexible and accurate reporting.

- **Chai**

**`npm install chai --save-dev`**

**`npm install chai-http --save-dev`**

**Chai** shines on the freedom of choosing the interface we prefer: **should**, **expect**, **assert** they are all available. We personally used _**should**_ for integration Tests cause it works well with nest objects. Lastly Chai HTTP addon allows Chai library to easily use assertions on HTTP requests which suits our needs.

- **Istanbul**

**`npm install --save-dev nyc`**

Istanbul is a great JavaScript test coverage tool that helped us add some coverage to our mocha tests. 

### Getting started

Few changes had to be made to the app before running tests:

**Step 1**: Make the app.js file exportable.

**Step 2**: Add environment configurations for various environments.

**Step 3**: Create a testing database and connect to it if the app is running in a testing environment .

**Step 4**: Start writting integration tests for the API.

## End to End Tests

E2E tests report available [here](https://e2e-report.netlify.app/ "e2e tests")

E2E tests live demo [here](https://www.youtube.com/watch?v=mJZop5IRazU&feature=youtu.be "live demo")

### Prerequisites & Tools

- **Puppeteer**

**`npm install --save-dev puppeteer`**

**Puppeteer** is browser automation Node library which provides a high-level API to control Chrome or Chromium. It runs headless by default, but can be configured to run full non-headless Chrome or Chromium which helps while debugging.

Puppeteer enables us to control a Chrome and execute common actions, much like in a real browser - _programmatically_, through a decent API. Put simply, it’s a super useful and easy tool for automating, testing and scraping web pages over a headless mode or headful either.

It's important to note that Puppeteer is not a testing tool. It doesn't come with built in testing assertions, it's just a tool for controlling the browser. But if it's used along with real testing tools such as Mocha & Chai, we get a really interesting framework that allows us to test our app as if it was being used by a user. In another words the combination of Puppeteer, Mocha & Chai helps us test our app from the user's perspective.

