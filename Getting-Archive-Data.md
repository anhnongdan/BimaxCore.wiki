+ When UI or Archiver request archive data, they make a call to core/Archive.

The first thing CoreArchive does is get idarchive.

In cacheArchiveIdsAfterLaunching @ core/Archive

+ Invalidate report if needed
+ Filter out request with date sooner that site's create date or in future
+ getArchiveIdAndVisits@ArchiveSelector (DataAccess) is the one that really get the idarchive
-> This function (or the whole process as well) get the ts_archived time of the archive data to look at from getMinTimeArchiveProcessed@Loader (ArchiveProcessor) 

=> The Loader determineIfArchivePermanent by compare EndDate of Request with now.