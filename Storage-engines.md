WT1 features pluggable storage engines, allowing you to select an implementation suitable to your requirements.

# Configuration
Storage engines are configured in the `config.properties` file.

The Java class to use is specified in the `storage.class` parameter.

Specific configuration for each engine must be put in `storage.params.PARAMNAME` parameter. The available `PARAMNAME`s depend on the selected storage engine.

File `config-sample.properties` contains a sample configuration for each of the storage engines except Flume. File `config-flume.properties` contains a sample configuration for the Flume storage engine.

# The filesystem storage engine
With this storage, the events are reported in flat CSV files on the local filesystem of the servlet container. The files are compressed using GZip.

The backend server creates a new file when the previous one reaches a configurable size (before compression) or when a configurable time interval has elapsed and an event is received.

The files have a naming schema like `ROOT_DIR/YYYY/MM/DD/HH/MM-SS.log.gz` when closed. Files being written have a temporary name starting with an underscore (_) character, so they can be ignored  by processes reading the output directories. These temporary files are not removed on abnormal termination, and any partially-written data they may contain may be manually retrieved if needed.

_The local filesystem storage cannot be used on the GAE application implementation_

## Configuration

The class for this storage is `com.dataiku.wt1.storage.FSStorageProcessor`

| Parameter name | Description |
|------|------|
| `rootDir` | Absolute path to the folder where the logs must be stored. |
| `newFileTriggerSize` | (Optional) Size in bytes, which, when reached by the log data (before compression) triggers the creation of a new file. Default: 1 MB |
| `newFileTriggerInterval` | (Optional) Interval in seconds, which, when elapsed, triggers the creation of a new file on the next event received. If this parameter is zero, interval-based file creation is disabled. Default: 0 |

## Sample configuration
```
storage.class=com.dataiku.wt1.storage.FSStorageProcessor
storage.params.rootDir=/data/tracker/
# Create a new file after 100MB of tracking data or at least once a day
storage.params.newFileTriggerSize=100000000
storage.params.newFileTriggerInterval=86400
```

# The Google Cloud Storage (for GAE) storage engine

With this storage, the events are reported in flat CSV files on the Google Cloud Storage service.The files are compressed using GZip.

**CAUTION: This storage engine can ONLY be used when using the GAE backend server implementation**

The backend server creates a new file when the previous one reaches a configurable size (before compression) or when a configurable time interval has elapsed and an event is received.

The files have a naming schema like `BUCKET/YYYY/MM/DD/HH/MM-SS-BACKEND_ID.log.gz`

## Authentication

The GCS-for-GAE processor does not require any authentication. This task is performed by the GAE infrastructure, which automatically authentifies to GCS.

Please read the Google documentation for configuring your GAE project to identify to GCS : [https://developers.google.com/appengine/docs/java/googlestorage/overview#Prerequisites] (Steps 2 to 5)

## Configuration

The class for this storage is `com.dataiku.wt1.storage.GCSGAEStorageProcessor``

| Parameter name | Description |
|-----|-----|
| `bucketName` | The GCS bucket name where the logs must be stored. |
| `newFileTriggerInterval` | (Optional) Interval in seconds, which, when elapsed, triggers the creation of a new file on the next event received. If this parameter is zero, interval-based file creation is disabled. Default: 0 |
| `newFileTriggerSize` | (Optional) Size in bytes, which, when reached by the log data (before compression) triggers the creation of a new file. Default: 1 MB |

## Sample configuration
```
storage.class=com.dataiku.wt1.storage.GCSGAEStorageProcessor
storage.params.bucketName=my-gcs-bucket
# Create a new file after 100MB of tracking data or at least once a day
storage.params.newFileTriggerSize=100000000
storage.params.newFileTriggerInterval=86400
```

