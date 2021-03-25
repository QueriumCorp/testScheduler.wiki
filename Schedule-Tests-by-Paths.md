To schedule a test based on paths, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a list of path IDs and `settings` specifies the test configuration. 

Example:
```Mathematica
  scheduleTest[
    <|"paths"->{1,2,3,4}|>, 
    <|
      "name"->"testRunPath",
      "author"->"maria@querium.com",
      "gitBranch"->"mr-dev",
      "gitHash"->"4889298c3218f2dc0ea231d07340b8f7dc5942d3"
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