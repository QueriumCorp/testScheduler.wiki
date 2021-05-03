Recurring tests can be scheduled based on [Jira filter](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Jira-Filter), [JQL](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-JQL), [questions](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Questions), and [paths](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Paths). To create a recurring schedule, make sure to configure **"gitBranch"** and **"rrule"**. When it's time to schedule a recurring test, the scheduler pulls the latest codebase on "gitBranch" to create a test. If the codebase isn't updated since the last run, the scheduler will not create any test. "rrule" configuration specifies how often a test should be scheduled since the day the schedule is created. "rrule" options are 
* "x_DAYS" (every x days)
* "DAILY"(every 1 day)
* "WEEKLY"(every 7 days)
* "MONTHLY" (every 30 days)
* "YEARLY" (every 365 days)

For example to create a weekly recurring test based on a Jira filter, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a filter in Jira and `settings` specifies the test configuration. 

When scheduling tests based on a Jira filter, make sure the filter is for retrieving QUES IDs. These QUES IDs will be used for creating the test. Jira filters can be found at https://querium.atlassian.net/jira/filters    

Example:
```Mathematica
  scheduleTest[
    <|"useFilter"->"aFilterNameInJira"|>, 
    <|
      "name"->"weeklyRecurringTest",
      "author"->"maria@querium.com",
      "gitBranch"->"mr-dev",
      "rrule"->"FREQ=5DAYS"
    |>
  ]
```
More `settings` options can be found at https://github.com/QueriumCorp/testScheduler/wiki/Settings