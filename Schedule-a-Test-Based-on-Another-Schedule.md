To schedule a test based on another schedule, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains an ID of another test schedule and `settings` specifies the test configuration. 

Example:
```Mathematica
  scheduleTest[
    <|"useScheduleId"->6|>, 
    <|
      "name"->"nameForTheTestSchedule",
      "author"->"rower.for.life@gmail.com",
      "gitBranch"->"mr-dev",
      "gitHash"->"4889298c3218f2dc0ea231d07340b8f7dc5942d3",
      "mmaVersion"->"12.2"
    |>
  ]
```
More `settings` options can be found at https://github.com/QueriumCorp/testScheduler/wiki/Settings