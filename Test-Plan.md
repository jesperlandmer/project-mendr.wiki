## Introduction

<sub>The system is a web & native based service that will present geographically bound events created by it's users. The system is based on the Node.js cross-platform, and is using MySQL as the persistent data handler. On the client side, we're using Vue.js as our Javascript framework. Tests are made to validate the applications functional and qualitative requirements.</sub>

<sub>**Important notice!** Some test run files(*.js) will be dependent on environmental variables, ask administrator for permission to use these, or set your own.</sub>

<sub>Testing will be done after each iteration.</sub>

## Objectives

#### Test Objectives
* <sub>Identify what should be tested in the system </sub>
* <sub>List the resources that needs testing</sub>
* <sub>Define the requirements</sub>
* <sub>Testing Strategies</sub>
* <sub>Test Cases</sub>

## Tests

#### Accommodations

<sub>Each test plan is a reflection on the current iteration. The test plan will be documented with the following scheme: objectives, scope, requirements, strategy and assignments.</sub>

<sub>There will also be linked Test Cases belonging to the iteration test plan. A risk list for each test plan will not be accommodated since the risks are already defined in a separate document.</sub>

#### Iterations / Test Reports

* <sub>[4/4/2017-9/4/2017 - Iteration 1 / Test Report 1](https://github.com/1dv430/jp222vq-project/wiki/Test-Plan-&-Report-1)</sub>
* <sub>[9/4/2017-16/4/2017 - Iteration 2 / Test Report 2](https://github.com/1dv430/jp222vq-project/wiki/Test-Plan-&-Report-2)</sub>
* <sub>[16/4/2017-27/4/2017 - Iteration 3, 4 / Test Report 3](https://github.com/1dv430/jp222vq-project/wiki/Test-Plan-&-Report-3)</sub>
* <sub>[27/4/2017-10/5/2017 - Iteration 5 / Test Report 4](https://github.com/1dv430/jp222vq-project/wiki/Test-Plan-&-Report-4)</sub>
* <sub>[27/4/2017-10/5/2017 - Client Side / Test Report 5](https://github.com/1dv430/jp222vq-project/wiki/Test-Plan-&-Report-5)</sub>
* <sub>[8/5/2017-15/5/2017 - Client Side / Test Report 6](https://github.com/1dv430/jp222vq-project/wiki/Test-Plan-&-Report-6)</sub>
* <sub>[15/5/2017-28/5/2017 - Final Test Report](https://github.com/1dv430/jp222vq-project/wiki/Final-Test-Report)</sub>

## Requirements

<sub>The tests will depict on these vital requirements:</sub>

* <sub>Functional</sub>
* <sub>Performance</sub>
* <sub>User Interface</sub>
* <sub>Security</sub>

## Strategy

#### Exploratory/Manual Testing
<sub>Most exploratory/manual testing will be performed without further documentation and objectives. The system is tested as the development procedures. There will be an exploratory/manual test for a potential user in the end-game, which will include a step-by-step instruction for the user to test on the application.</sub>

#### Unit Testing
<sub>The strategy is ought to define the test cases before any test run files implementation. The strategy is thought to first create the test cases to define more in detail what the increment should do. The test cases will provide a guideline for implementing the functionality, as the implementation will aim to pass the test. When the implementation is done, the test implementation will begin.</sub>

![](http://i.imgur.com/xmZ8Uyc.png)

## Techniques

<sub>I will test on both unit and component level. There will also be testing of the error management. If the increment passes the test implementation, the iteration is done. If not, I will improve the functionality to pass the tests.</sub>

<sub>**Obs!** Haven't investigated testing techniques for **native apps** yet. Will increment the specification.</sub>

##### Server

<sub>[Mocha](https://mochajs.org/)</sub><br>
<sub>"Mocha is a feature-rich JavaScript test framework running on Node.js and in the browser, making asynchronous testing simple and fun. Mocha tests run serially, allowing for flexible and accurate reporting, while mapping uncaught exceptions to the correct test cases."</sub><br><br>
<sub>[Chai](http://chaijs.com/)</sub><br>
<sub>"Chai is a BDD / TDD assertion library for node and the browser that can be delightfully paired with any javascript testing framework."</sub><br><br>
<sub>[Zombie](http://zombie.js.org/)</sub><br>
<sub>"Zombie.js is a lightweight framework for testing client-side JavaScript code in a simulated environment. No browser required."</sub><br><br>
<sub>[SuperTest](https://github.com/visionmedia/supertest)</sub><br>
<sub>Provides a high-level abstraction for testing HTTP</sub><br><br>
<sub>[Postman](https://github.com/visionmedia/supertest)</sub><br>
<sub>Plugin to test application API workflow</sub><br>

##### Client

<sub>[Mocha](https://mochajs.org/)</sub><br>
<sub>"Mocha is a feature-rich JavaScript test framework running on Node.js and in the browser, making asynchronous testing simple and fun. Mocha tests run serially, allowing for flexible and accurate reporting, while mapping uncaught exceptions to the correct test cases."</sub><br><br>
<sub>[Chai](http://chaijs.com/)</sub><br>
<sub>"Chai is a BDD / TDD assertion library for node and the browser that can be delightfully paired with any javascript testing framework."</sub><br><br>
<sub>[jsdom](https://github.com/tmpvar/jsdom)</sub><br>
<sub>Emulate a web browser to be used for testing</sub><br><br>
<sub>[Chrome](https://www.google.se/chrome/browser/desktop/)</sub>

## Milestones

#### Time Schedule

|<sub>Test</sub>|<sub>Week</sub>|
|--------|--------|
|<sub>Test Report 1</sub> |<sub>V. 15</sub>|
|<sub>Test Report 2</sub> |<sub>V. 16</sub>|
|<sub>Test Report 3</sub> |<sub>V. 17</sub>|
|<sub>Test Report 4</sub> |<sub>V. 18</sub>|
|<sub>Test Report 5</sub> |<sub>V. 19</sub>|
|<sub>Test Report 6</sub> |<sub>V. 20</sub>|
|<sub>Test Report 7</sub> |<sub>V. 21</sub>|
|<sub>User Interface Tests</sub> |<sub>V. 21</sub>|