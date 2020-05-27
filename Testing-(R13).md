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

There are none simply because of how the API is implemented. For instance we have a user entity in our application, we could have created a service or function that returns specifically a list of all users without interacting with a database at all but we didn't. What we did instead is have that function that returns a list of all users communicate directly with the database which means we can't unit test that function because it's tightly coupled to the database. 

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

- **Mochawesome**

**`npm install --save-dev mochawesome`**

**Mochawesome** is a custom reporter for use with the Javascript testing framework. All our tests report we made by the Mochawesome library. 


### Getting started

Few changes had to be made to the app before running tests:

**Step 1**: Make [app.js](https://github.com/danny00747/mean-stack-web-app/blob/master/app.js "app.js") exportable.

**Step 2**: Add environment configurations for various environments.

**Step 3**: Create a testing database and connect to it if the app is running in a testing environment .

**Step 4**: Start writting integration tests for the API.

## End to End Tests

E2E tests report available [here](https://e2e-report.netlify.app/ "e2e tests")

E2E tests live demo [here](https://www.youtube.com/watch?v=mJZop5IRazU&feature=youtu.be "live demo")

### Prerequisites & Tools

- **Puppeteer**

**`npm install --save-dev puppeteer`**

**Puppeteer** is a browser automation Node library from the Google Chrome team which enables us to control a Chrome or Chromium and execute common actions, much like in a real browser - _programmatically_, through a decent API. Put simply, it’s a super useful and easy tool for automating, testing and scraping web pages. It runs headless by default, but can be configured to run full non-headless Chrome or Chromium which helps while debugging.

It's important to note that Puppeteer is not a testing tool. It doesn't come with built in testing assertions, it's just a tool for controlling the browser. But if it's used along with real testing tools such as Mocha & Chai, we get a really interesting framework that allows us to test our app as if it was being used by a user. In another words the combination of Puppeteer, Mocha & Chai helps us test our app from the user's perspective.

- **Example of an E2E Test**

```js
 describe('/POST Login', async () => { 
    
       it('it should login a user', async () => {

            expect(await page.$eval('#formTitle', e => e.innerText))
                .to.eql("Log in to your account");

            expect(await page.$eval('#submitBtn', btn => btn.disabled)).eql(true);

            const pseudo = await page.$('#pseudo'); //
            const password = await page.$('#password');
            const submit = await page.$('#submitBtn');

            await pseudo.click({ clickCount: 3 });
            await pseudo.type('dan500@gmail.com');

            await password.click({ clickCount: 3});
            await password.type('az#azx=3*ùâzH2é01');

            expect(await page.$eval('#submitBtn', btn => btn.disabled)).eql(false);

            await submit.click();
            await page.waitForNavigation();

            expect(page.url()).eql('http://localhost:4200/dashboard');

            const logoutBtn = await page.$('#logoutBtn');
            await logoutBtn.click();
            await page.waitForNavigation();

            expect(page.url()).eql('http://localhost:4200/login');

        });
 }); 
```