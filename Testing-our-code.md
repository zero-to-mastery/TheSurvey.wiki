### Introduction

The *package.json* file now contains instructions that allow using [mocha](https://mochajs.org/)/[chai](http://www.chaijs.com/guide/) to create and run [unit tests](https://en.wikipedia.org/wiki/Unit_testing) to check functionality of our codebase. 

`npm run test` command will run all tests that are contained within "*.spec.js" files, which you can put anywhere within the project folders. `npm run test-debug` will start a debug server, that you can use to de-bug your test cases.

### An example of a test file

```javascript
const chai = require('chai');

// Creates a test suite named "Test suite"
describe("Test suite", function(){
    // Creates a test case "should equal 4"
    it("should equal 4", function(){
        // describe() and it() are parts of mocha, they are used to create test suites and test cases
        // We are using chai to do the assertions and test stuff.
        chai.expect(2+2).to.equal(4);
    });
});
```

this small example already shows most things you need to get started with unit testing! `describe()` and `it()` create test cases which are then automatically run by *mocha* in sequence. `expect()` creates a test object with [a lot of methods you can use for different scenarios](http://www.chaijs.com/api/bdd/). Mocha also provides utilities to [run code at different stages of the test run](https://mochajs.org/#hooks), [select only specific tests to be executed](https://mochajs.org/#exclusive-tests), [set timeout timers](https://mochajs.org/#timeouts) and more.