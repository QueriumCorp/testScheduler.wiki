To schedule a test based on JQL, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a JQL string for Jira and `settings` specifies the test configuration. 

When scheduling tests based on JQL, make sure the query is for retrieving QUES IDs. The JQL string is the same as what you would use at querium.atlassian.net/issues in the advanced mode. All double quotes in the query must be skipped by **backslash (\\)**. The api responds with a list of QUES IDs retrieved from the JQL.   

Example:
```Mathematica
  scheduleTest[
    <|"jql"->"project = QUES AND Labels = CSULAWeek01 AND Labels != NotRoverReady AND Labels != HasStepWiseVariants AND \"Mathematica Specification\" !~ MatchSpec"|>, 
    <|
      "name"->"testRunQuestion",
      "author"->"maria@querium.com",
      "gitBranch"->"mr-dev",
      "gitHash"->"4889298c3218f2dc0ea231d07340b8f7dc5942d3"
    |>
  ]
```
More `settings` options can be found at https://github.com/QueriumCorp/testScheduler/wiki/Settings