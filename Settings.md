The settings options in 

scheduleTest[jiraReq_Association, **settings_Association:<||>**]:

```Mathematica
<|
  "name"->mkName[], (* Test name. If not given, it defaults to a current timestamp. *)
  "author"->"maria@querium.com", (* Tester's email address for sending notification. Default is Maria's email. *)
  "gradeStyle"->"gradeBasicAlgebra", (* NOT USED *) 
  "policies"->"$A1$", (* NOT USED *)
  "skipStatuses"->{"invalid"}, (* Exclude paths that have any of these status *)
  "limitPaths"->-1, (* Limit number of paths in a question. If a question has more paths than <limitPaths>, randomly sample <limitPaths> of them. -1 indicates all paths in a question. This setting doesn't apply for testing based on paths *)
  "limitStepTime"->1800, (* NOT USED *)
  "limitSteps"->-1, (* NOT USED *)
  "limitPathTime"->3600, (* Kill a path-test after 3600 seconds (60 minutes) *)
  "gitBranch"->"dev", (* Specify a GitHub branch. Default is "dev" *)
  "gitHash"->"latest", (* Specify a git hash in the branch. Default is "latest". HIGHLY RECOMMEND TO USE A SPECIFIC HASH! *)
  "mmaVersion"->"11.1", (* Specify a Mathematica version a test is scheduled to run. It defaults to 11.1 *)
  "timeOutTime"->60, (* NOT USED *)
  "rrule"->"", (* recurrence options: "FREQ=DAILY" for every 1 day, "FREQ=WEEKLY" for every 7 days, "FREQ=MONTHLY" for 30, "FREQ=YEARLY" for 365 *)
|>
```