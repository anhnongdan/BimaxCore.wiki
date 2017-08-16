@Refer: A_2.2_5_TrackingProcess_CallFlow.xlsx
https://piwik.org/faq/new-to-piwik/faq_47/ 
https://forum.piwik.org/t/no-tracking-of-downloads-in-3-0/22403


+ It's scope of core/Tracker: 

-core/Tracker/Request::public function getParam($name)  
show all params that Piwik Tracker uses to process a Tracking Request.  
=> For log importing, the params are Parsed and Filled by import_logs.py(??!!)  

-core/Tracker/TableLogAction::guessActionTypeFromSegment($segmentName)  
 => It assumes the keywords are included in the request URL.  

***  
++ About import_logs.py:  
#1932: check_static  
static needs --enable-static option to works

#1942: check_download  
=> With default value on #60 and #64 lines: 
```
``STATIC_EXTENSIONS = set((``
    ``'gif jpg jpeg png bmp ico svg svgz ttf otf eot woff woff2 class swf css js xml robots.txt webp'``
``).split())``

``DOWNLOAD_EXTENSIONS = set((``
    ``'7z aac arc arj asf asx avi bin csv deb dmg doc docx exe flac flv gz gzip hqx '``
    ``'ibooks jar json mpg mp2 mp3 mp4 mpeg mov movie msi msp odb odf odg odp '``
    ``'ods odt ogg ogv pdf phps ppt pptx qt qtm ra ram rar rpm rtf sea sit tar tbz '``
    ``'bz2 tbz tgz torrent txt wav webm wma wmv wpd xls xlsx xml xsd z zip '``
    ``'azw3 epub mobi apk'``
``).split())``
``` 

++ Take a look at Logs import summary:  

`Logs import summary`
`-------------------`

    `10400 requests imported successfully`
    `0 requests were downloads`
    `0 requests ignored:`
        `0 HTTP errors`
        `0 HTTP redirects`
        `0 invalid log lines`
        `0 requests did not match any known site`
        `0 requests did not match any --hostname`
        `0 requests done by bots, search engines...`
        `0 requests to static resources (css, js, images, ico, ttf...)`
        `0 requests to file downloads did not match any --download-extensions`

`Website import summary`
`----------------------`

    `10400 requests imported to 1 sites`
        `1 sites already existed`
        `0 sites were created:`

    `0 distinct hostnames did not match any existing site:`




