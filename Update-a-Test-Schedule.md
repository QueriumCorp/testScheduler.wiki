Once a test is scheduled, a row is added in the testSchedule table in UDB. If there is need to update a value of a field in the table, use the modTestSchedule function. 

We have the testScheduler service. It runs every 10 minutes to schedule any "pending" tests from the testSchedule table. Once the service picks a "pending" test, it changes its status to "running". The status is changed to "success"* . If you happen to realize that you made a mistake in your request, you may have some time to fix it before its status changes to "running" or "success". If you unable to fix the mistake in time. It is better to just change its status to "kill" and create a new one.

`modScheduleTest[id_Integer, field_String, newVal_]`, where 
* id: test ID
* field: a field name in the testSchedule table
* newVal: a new value to update the field
 
Field names and corresponding values in the testSchedule table:
* `modScheduleTest[id_Integer, "name", "someName"]`
* `modScheduleTest[id_Integer, "name", "someName"]`
* `modScheduleTest[id_Integer, "jira", <|"questions"->{"QUES-6048","QUES-11413","QUES-12850"}|>]` (* the value is same as scheduling tests *)
* `modScheduleTest[id_Integer, "author", "someEmail@querium.com"]`
* `modScheduleTest[id_Integer, "gradeStyle", "someString"]`
* `modScheduleTest[id_Integer, "policies", "someString"]`
* `modScheduleTest[id_Integer, "skipStatuses", {"statusValue1", "statusValue2"}]`
* `modScheduleTest[id_Integer, "status", "someString"]` (* Options: "pending", "kill", "pause", "unpause", or "delete" *)
* `modScheduleTest[id_Integer, "limitPaths", 5]`
* `modScheduleTest[id_Integer, "priority", 3]`
* `modScheduleTest[id_Integer, "limitPathTime", ""]` (* Not implemented *)
* `modScheduleTest[id_Integer, "host", ""]` (* Not implemented *)
* `modScheduleTest[id_Integer, "gitBranch", "someGitHubBranch"]`
* `modScheduleTest[id_Integer, "gitHash", "someGitHash"]`
* `modScheduleTest[id_Integer, "mmaVersion", "12.2"]` (* Supported versions: 11.2 or 12.2 *)
* `modScheduleTest[id_Integer, "timeOutTime", ""]` (* Not implemented *)
* `modScheduleTest[id_Integer, "rrule", "DAILY"]` (* [More options](https://github.com/QueriumCorp/testScheduler/wiki/Schedule-Recurring-Tests) *)
* `modScheduleTest[id_Integer, "msg", "someString"]`


\* "scheduled" status will replace "success" at some point. Evan will work on this.