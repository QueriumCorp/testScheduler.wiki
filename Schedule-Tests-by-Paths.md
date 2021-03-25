To schedule a test based on paths, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a list of path IDs and `settings` is a configuration of the test. 

Example:
```Mathematica
  scheduleTest[
    <|"paths"->{1,2,3,4}|>, 
    <|
      "name"->"testRunPath",
      "author"->"maria@querium.com",
      "gitBranch"->"dev",
      "gitHash"->"d12852ff4eb1cd4117f86ce99e3e0f5fd6ca5445"
    |>
  ]
```
Other `settings` configuration options are
* "gradeStyle"->"gradeBasicAlgebra",
* "policies"->"$A1$",
* "skipStatuses"->{"invalid"},
* "status"->"pending",
* "limitPaths"->-1,
* "limitStepTime"->1800,
* "limitSteps"->-1,
* "limitPathTime"->3600,
* "host"->"0.0.0.0",
* "pid"->-1,
* "gitBranch"->"dev",
* "gitHash"->"latest",
* "mmaVersion"->"11.1",
* "timeOutTime"->60,
* "ruleMatchTimeOutTime"->120,