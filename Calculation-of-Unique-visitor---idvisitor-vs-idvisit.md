**TL, DR:**
UserId needs to be generated at client side ('your website') and sent over to Piwik.
Or piwik need to know the config_id of each visit to match unique visitor.

core/Tracker/Request::getVisitorId -> this tries to get a 'best' visitor id out of Tracking request.
Request::getForcedUserId and getForceVisitorId get the 'uid' and 'cid' in tracker HTTP requests.

Core/Tracker/Visit::setNewVisitorInformation -> set a config_id for visitor to identify the visitor
$configId = $this->request->getMetadata('CoreHome', 'visitorId'); 

plugins/CoreHome/Tracker/VisitorRequestProcessor:: processRequestParams
`// visitor recognition`
        `$visitorId = $this->userSettings->getConfigId($request, $ip);`
        `$request->setMetadata('CoreHome', 'visitorId', $visitorId);`

        `$isKnown = $this->visitorRecognizer->findKnownVisitor($visitorId, $visitProperties, $request);`
        `$request->setMetadata('CoreHome', 'isVisitorKnown', $isKnown);`

        `$isNewVisit = $this->isVisitNew($visitProperties, $request);`
        `$request->setMetadata('CoreHome', 'isNewVisit', $isNewVisit);`

        `return false;`

**=> core/Tracker/Settings::getConfigId**

LogAggregator: queryVisitsByDimension -> getVisitsMetricFields
=>  
Metrics::INDEX_NB_UNIQ_VISITORS               => "count(distinct " . self::LOG_VISIT_TABLE . ".idvisitor)",
            
Metrics::INDEX_NB_UNIQ_FINGERPRINTS           => "count(distinct " . self::LOG_VISIT_TABLE . ".config_id)", 



https://piwik.org/faq/general/faq_21418/
https://piwik.org/docs/user-id/#about-user-id