To schedule a test based on a Jira filter, call the following Mathematica function

`scheduleTest[jiraReq_Association, settings_Association:<||>]`, where `jiraReq` contains a filter in Jira and `settings` specifies the test configuration. 

When scheduling tests based on a Jira filter, make sure the filter is for retrieving QUES IDs. These QUES IDs will be used for creating the test. Jira filters can be found at https://querium.atlassian.net/jira/filters    

Example:
```Mathematica
  scheduleTest[
    <|"useFilter"->"aFilterNameInJira"|>, 
    <|
      "name"->"testRunQuestion",
      "author"->"maria@querium.com",
      "gitBranch"->"mr-dev",
      "gitHash"->"4889298c3218f2dc0ea231d07340b8f7dc5942d3"
    |>
  ]
```
More `settings` options can be found at https://github.com/QueriumCorp/testScheduler/wiki/Settings