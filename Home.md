# Testing System
The testing system consists of five micro-services: testScheduler, testServer, testResult, testClean, and testMonitor. testScheduler, testResult, testClean, and testMonitor are designed to have only one instance of them. Currently, they all are hosted on ai00 (swProd00). On the other hand, we can run multiple instances of testServer. Currently, a testServer is running on ai03 (swProd03) with mma 12.2, and another testServer on ai00 (swProd00) with mma 11.2. 

[Some implementation notes on the testing system can be found here.](https://docs.google.com/document/d/1EHvEFBe5vos0jt4-UA_k7Xwymz03KPtDzl77pp2fb3U/edit?usp=sharing).

## testScheduler
When a user schedules a test, a row is added in the testSchedule table in UDB. testScheduler wakes up every `someMinute` and checks the testSchedule table for any row with the `schedule` status. `jira` field in the row indicates a test basis. The basis can be:

* [Schedule Tests by Jira Filter](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Jira-Filter)
* [Schedule Tests by JQL](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-JQL)
* [Schedule Tests by Paths](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Paths)
* [Schedule Tests by Questions](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Questions)
* [Schedule a Test Based on Another Schedule](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-a-Test-Based-on-Another-Schedule)

Based on the basis a test is scheduled and its paths are adding to the testPath table in UDB. The new rows have the _pending_ status. This indicates paths are ready to be tested.

You can also schedule a recurring test:
* [Schedule Recurring Tests](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Recurring-Tests)

Settings in a schedule can control mma version, a limited number of paths in a question, git branch, and git hash. [More settings options are here](https://github.com/QueriumCorp/testScheduler/wiki/Settings).

## testServer
testServer constantly checks the testPath table for any pending paths. If it find one, it spawns a mma kernel to test the pending path. The number of spawns of the mma kernels is limited to the number mma licenses available on a server. It can be configured in .env. Transition of the status states in the testPath table: `pending`->`acqured`->`running`->`success` or `fail`

[More info](https://github.com/QueriumCorp/testServer/wiki)

## testResult
When a test is done, testResult summarizes the result, produces xxx_full.txt, xxx_lite.txt, xxx_meta.json, xxx_status.json and xxx__result.zip , and sends a email to test author.

[More info](https://github.com/QueriumCorp/testResult/wiki)

## testClean
testClean cleans any test schedule that is

* in the `notified` status and older than `30` days
* in the `delete` status

[More info](https://github.com/QueriumCorp/testClean/wiki)

## testMonitor
testMonitor responsible for killing, pausing, and unpausing any scheduled tests.

* To kill a test: update the status in testSchedule to `kill`
* To pause a test: update the status in testSchedule to `pause`
* To unpause a test: update the status in testSchedule to `unpause`

[More info](https://github.com/QueriumCorp/testMonitor/wiki)