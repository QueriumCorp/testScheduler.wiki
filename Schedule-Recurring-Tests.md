Recurring tests can be scheduled based on [Jira filter](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Jira-Filter), [JQL](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-JQL), [questions](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Questions), and [paths](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Tests-by-Paths). To create a recurring schedule, make sure to configure **"gitBranch"** and **"rrule"**. When it's time to schedule a recurring test, the scheduler pulls the latest codebase on "gitBranch" to create a test. If the codebase isn't updated since the last run, the scheduler will not create any test. "rrule" configuration specifies how often a test should be scheduled since the day the schedule is created. The recurrence is based on two information:
* "FREQ": required field specifies the interval type
* ["INTERVAL"]: optional field - a positive integer specifies interval between the given frequency. It defaults to 1.

The value of "FREQ" can be:
* "DAILY"(every 1 day)
* "WEEKLY"(every 7 days)
* "MONTHLY" (every 30 days)
* "YEARLY" (every 365 days)

## Mathematica function
`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a filter in Jira and `settings` specifies the test configuration. 

When scheduling tests based on a Jira filter, make sure the filter is for retrieving QUES IDs. These QUES IDs will be used for creating the test. Jira filters can be found at https://querium.atlassian.net/jira/filters    

## Examples
A bi-weekly recurring test based on a Jira filter

```Mathematica
  scheduleTest[
    <|"useFilter"->"aFilterNameInJira"|>, 
    <|
      "name"->"weeklyRecurringTest",
      "author"->"rower.for.life@gmail.com",
      "gitBranch"->"mr-dev",
      "rrule"->"FREQ=WEEKLY;INTERVAL=2"
    |>
  ]
```

Create a recurring test that runs every 5 days based on questions "QUES-6018" with sample size of 5

```Mathematica
  scheduleTest[
    <|"questions"->{"QUES-6018"}|>, 
    <|
      "name"->"recurringEvery5Days",
      "author"->"rower.for.life@gmail.com",
      "gitBranch"->"mr-dev",
      "rrule"->"FREQ=DAILY;INTERVAL=5",
      "limitPaths"->5
    |>
  ]
```

Create a recurring test that runs every month based on paths

```Mathematica
  scheduleTest[
    <|"paths"->{1,2,3,4}|>, 
    <|
      "name"->"recurringEveryMonth",
      "author"->"rower.for.life@gmail.com",
      "gitBranch"->"mr-dev",
      "rrule"->"FREQ=MONTHLY"
    |>
  ]
```

## New Sample Set on Each Recurring Run
If a question has a lot of paths, you can sample its paths using the "limitPaths" configuration. For recurring tests, the same sample paths are tested on each run by default. If you want to sample a new set on each recurring run, use the "NEWSAMPLEON" configuration as shown below.

```Mathematica
scheduleTest[
    <|"questions"->{"QUES-6018"}|>, 
    <|
      "name"->"ebNewSampleOnEachRun",
      "author"->"rower.for.life@gmail.com",
      "gitBranch"->"dev",
      "rrule"->"FREQ=DAILY;INTERVAL=1;NEWSAMPLEON=TRUE",
      "limitPaths"->5,
      "mmaVersion"->"12.2"
    |>
  ]
```

More `settings` options can be found at https://github.com/QueriumCorp/testScheduler/wiki/Settings