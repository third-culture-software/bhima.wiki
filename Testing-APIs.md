### Integration Testing

Integration testing has many advantages: 
 1. It safeguards against regressions in API behavior
 2. It provides information on application performance
 3. It documents APIs used throughout the application

bhima uses [mocha](https://mochajs.org/) and [chai-http](http://chaijs.com/) for integration testing.  The tests are found in [server/test/api/](https://github.com/IMA-WorldHealth/bhima-2.X/tree/master/server/test/api).

#### Running Integration Tests
To run integration tests properly, the database must be rebuild, a server started, and then call mocha with the path to the API tests.  There is a bash [shell script](https://github.com/IMA-WorldHealth/bhima-2.X/blob/master/sh/integration-tests.sh) to automate this procedure.
```sh
# rebuild the database, build and start the server, and run mocha `/server/test/api/`
./sh/integration-tests.sh
```
Tests usually take only a few minutes.  Performance varies by machine, but the bottleneck is typically building the test database.

Integration tests are designed to ensure that all APIs have uniform behavior, and should test every possible HTTP endpoint. Complex endpoints (such as a `/search?paramA=valueA&paramB=valueB`) should have a variety of tests that demonstrate the endpoint can handle complex queries and fail gracefully.  Because integration tests are lightweight, more tests are generally better than fewer tests.

#### Writing Integration Tests
In order to create uniform behavior between APIs, bhima has [helper utilities](https://github.com/IMA-WorldHealth/bhima-2.X/blob/master/server/test/api/helpers.js) to facilitate writing new tests.  As always, see the source for full documentation.
```js
var chai = require('chai');
var helpers = require('./helpers');

// configure the test environment
helpers.configure(chai);
```

##### Testing Secure Routes
Most API tests are against protect routes which require a session.  There is a method `login()` to facilitate these types of tests.
```js
// get a chai-http instance to use
var agent = chai.request.agent(helpers.baseUrl);

// before each test, make sure we are signed in
beforeEach(helpers.login(agent));
```

##### Testing CRUD APIs
The most frequently created APIs are CRUD APIs that perform specific database actions via HTTP verbs and reply with specific HTTP status codes to indicate the result of the action.  Since these tests are so common, there are some utilities to help evaluate the status of a request.
```js

/**
 * asserts that the server sent a JSON-encoded response with status code 201.  The
 * response should contain either an ID (integer) or UUID (36 character length string).
 */
helpers.api.created(res);


/**
 * asserts that the server sent a JSON-encoded response with status code 204.  The
 * response should have an empty body.
 */
helpers.api.deleted(res);


/**
 * asserts that the server sent a JSON-encoded response with status code {code}.  The
 * response should contain the properties "code" (translatable error code) and "reason"
 * (human readable error message). 
 */
helpers.api.errored(res, code);


/**
 * asserts that the server sent a JSON-encoded response with status code 200.  The
 * response should be an array of length {length}.
 */
helpers.api.listed(res, length);
```

#### What should be tested?
Every HTTP endpoint should have at least one test.  For more complex endpoints, or endpoints that may return different results based on server state, there should be multiple tests.