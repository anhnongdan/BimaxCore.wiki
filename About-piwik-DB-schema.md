Conclusion: 
-> the actions of visit are stored in link_visit_action
-> log_action is independent analytic entity
-> link_visit_action is linked (foreign key) to log_action with idaction_name -> idaction
(** so user profile will select in link_visit_action and join it with log_action **)

=> for the detailed query, see plugins/Live/Visitor/Model::queryActionsForVisit

`LEFT JOIN " . Common::prefixTable('log_action') . " AS log_action
					ON  log_link_visit_action_tracker.idaction_url = log_action.idaction`

-> when log_link_visit_action is rotated, hits and bandwidth will be 0
-> when log_action is rotated, action related numbers will be all 0
- Total actions sometime is calculated differently from each page’s action???

**log_visit:** 1 record for each visit (new visit after 30 mins of inactivity)
 => need id_visitor to count unique visits, return visits...
with: visit_last_action_time, visit_first_action_time
=> The index_idsite_config_datetime index is used when trying to recognize returning visitors.

**log_action:** 1 record for each action type (may belongs to many visits (or visitors)) -> ‘actions’ is the definition that covers all other activity types: download, page view and outline (click on Download link (download link returns a file, and doesn’t open a new page), or click on external link). This include tracked events and when user search on your website search engine.
-> this table only describe the action itself without regard to visitor and idsite.
Why log action: Action types, such as a specific URL or page title, are analyzed as well as visits. Such analysis can lead to an understanding of, for example, which pages are more relevant to visitors than others.
**How to calculate action metrics: see plugins/Action/Metrics::getActionMetrics**

_**idaction in log_action is linked to idaction_url OR idaction_name OR idaction_event_category OR idaction_event_action in log_link_visit_action depend on the type of the action: log_action.type=1 ~ 16:**
**refer: https://developer.piwik.org/guides/persistence-and-the-mysql-backend**

**** Each action of a visit (which equivalents to 1 row in log_link_visit_action) can be broken down to several action types: name, url, etc. and link to many rows in log_action_**

**log_link_visit_action:** 
Visits also contain a list of actions, one for each action the visitor makes during the visit. Those are stored in the log_link_visit_action table.
The idsite and idvisitor columns are copied from the visit action's associated visit in order to avoid having to join the log_visit table in some cases.
+ needed to calculate page views (hit for cBimax) and bandwidth.
