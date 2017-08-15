For Plugins, see each product's wiki: https://github.com/anhnongdan/cBIMAX/wiki/How-Piwik-calculate-Metrics-for-Plugins


***
For Core, as action and other Metrics, pageviews, etc. are also calculated from log_visit.visit_total_action, log_visit.visit_total_search, so actually, these metrics can't be the sum of each subperiods as well.
+ Refer 2C07-3C-queryVisitByDimensions of CallFlow Doc: only visit_last_action_time is used to determine if the visit is in 'this' archive time range. 

- visit_last_action_time is updated every time new action of that visit is recorded (I think)  
visit 1 -> hour1 count 1, total_action: a, visit_length: b,  
visit 2 -> hour2 count 1, total_action: a+y, visit_length: b+z  
Over 2 hours: 2 visits, 2a+y total_action, 2b+z visit_length  