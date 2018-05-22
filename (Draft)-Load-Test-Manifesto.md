A manifesto for load testing along the lines of the [twelve-factor app](https://12factor.net).

## Codebase

**Load tests belong in the same VCS repo as the code they test.**

In the past load tests were often dotted around separate VCS repositories, or not even checked into a VCS. Load tests are first-class tests, and so they must live with their code.

## Test Harness

**Load tests are executable from the same test harness as your other tests.**

Load tests are both first-class code and first-class tests. Their definitions should be written in the same language as your other tests. They should be executed from the same test harness as your other tests.

## Portability

**Load tests should run everywhere your other tests can run.**

The rate (requests per second) can vary between your laptop, CI, and a load testing server, but the ability to execute them must not.

## Service Under Test

**Treat the HTTP Service Under Test as an attached resource.**

The code for a load test should not know whether your Service Under Test is running locally or on a remote server. To the test, it is simply an attached resource, accessed via a URL or other locator stored in the driver config.