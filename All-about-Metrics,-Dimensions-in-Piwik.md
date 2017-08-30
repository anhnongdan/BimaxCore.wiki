+ Piwik defined everything about Metrics in core/Metrics, i.e name, an id number to reduce archive data, default process metrics, metrics that are aggregated from log, etc...

+ Archive then base on these metrics to calculate the necessary data and insert into archive tables.

+ When a plugin or the core request the data. It just read the whole blob (or numeric) and then translate those metrics from id to view name to display on view.

+ Remember that metrics names must be translated before input to Visualization layer. Data comes right from DB has metrics id defined in core/Metrics