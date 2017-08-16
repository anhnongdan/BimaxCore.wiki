@Refer: A_2.2_5_TrackingProcess_CallFlow.xlsx

+ It's scope of core/Tracker: 

-core/Tracker/Request::public function getParam($name)  
show all params that Piwik Tracker uses to process a Tracking Request.  
=> For log importing, the params are Parsed and Filled by import_log.py(??!!)  

-core/Tracker/TableLogAction::guessActionTypeFromSegment($segmentName)  
 => It assumes the keywords are included in the request URL.  


