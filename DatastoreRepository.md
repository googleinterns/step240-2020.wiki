## DatastoreRepository is the implementation of the DataRepository interface

### Purpose
The purpose of this class is to serve as a translator between the Google Cloud Datastore - Spring Cloud GCP APIs, and the Fetcher and REST API components of this project. The functionality is described by the DataRepository interface, but this implementation is focused on the Google Cloud Datastore database implementation. 

### Data Model
All "revision" type entries are modeled after the BuildInfo class, for which the primary key "id" is the commit hash, and all other fields are properties of the resulting entity. Spring Cloud GCP API provides a seamless way of storing an `@Entity` annotated POJO into the Google Cloud Datastore.

### Implementation
The implementation of this class relies heavily upon the [Spring Cloud GCP Framework](https://spring.io/projects/spring-cloud-gcp#overview), since it greatly simplifies handling the nested structure of the BuildInfo class. The Spring Cloud GCP API is interleaved with the Google Cloud Datastore, since both `getLastRevisionEntries` and `deleteEntriesOlderThan` require more complicated queries, which aren't provided by the Spring Cloud GCP API. The create/update/get/delete methods work by delegating the save/save/findById/delete methods from the Spring Cloud GCP, while `getLastRevisionEntries` has to create a query for all "revision" entries, sort descending by timestamp, and limit the results starting from an offset.

### Cleanup
This component supports having a data retention policy, which allows an indirect control over how much disk space it uses to store the entries. The cleanup procedure is scheduled to happen every Sunday, at 00:00 server time using the cron-like Spring scheduler, by calling the `cleanup` method, and deleting all entries older than a specified date. This can be easily changed by modifying the `@Scheduled (cron = <cron options>)` annotation above the `cleanup` driver method.

The `getEarliestAliveTime` method provides the `cleanup` routine the date before which all entries are deleted, using the ttl parameter which is hard-coded inside DatastoreRepository. This parameter must be positive, else all entries will be deleted each time this routine runs.

This procedure can be also triggered on-demand, by calling the `deleteEntriesOlderThan` method, and specifying the time before which all other entries to be deleted.

The deletion works by querying the database for all "revision" type entries, sorts them by timestamp, and filters for those that are older than the given "delete before" date. Each of those entries are then sequentially deleted from the database.