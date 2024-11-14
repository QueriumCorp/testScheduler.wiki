To schedule a test based on questions, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a list of QUES IDs and `settings` specifies the test configuration. 

Example:
```Mathematica
  scheduleTest[
    <|"questionIds" -> {90269, 90252}|>, 
    <|
      "name"->"someTestName",
      "author"->"rower.for.life@gmail.com",
      "gitBranch"->"mr-dev",
      "gitHash"->"4889298c3218f2dc0ea231d07340b8f7dc5942d3",
      "limitPaths"->10,
      "mmaVersion"->"12.2"
    |>
  ]
```
More `settings` options can be found at https://github.com/QueriumCorp/testScheduler/wiki/Settings