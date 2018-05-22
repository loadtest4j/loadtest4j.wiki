A manifesto for load testing along the lines of the [twelve-factor app](https://12factor.net).

## Codebase

**Store load tests in the same VCS repo as the code they test.**

In the past load tests were often dotted around separate VCS repositories, or not even checked into a VCS. To ensure that code stays in sync with its load tests, the two are kept together.

## Test Harness

**Write load tests in the same test harness as your other tests.**

Load tests are first-class tests. They should be executable from the same test harness as your other tests.

## Portability

**Load tests run everywhere that your other tests can run.**

The rate (requests per second) can vary between your laptop, CI, and a load testing server, but the ability to execute them must not.

## Drivers

**Decouple the load test definition from the driver that executes it.**

The code for a load test is defined in terms of an abstract DSL for load testing. It is not defined in terms of the driver(s) that execute it.

It should be possible to run the same load test suite using one driver on your laptop, and another driver on a load testing server.

## Service Under Test

**Treat the HTTP Service Under Test as an attached resource.**

The load test does not know whether your Service Under Test is running locally or on a remote server. To the test, it is simply an attached resource, accessed via a URL or other locator stored in the driver config.