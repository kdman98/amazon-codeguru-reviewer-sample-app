# Context: shipmentEvents Module

> This document covers the shipmentEvents Lambda handler and related utilities for processing shipment tracking events from S3 buckets. This is scoped documentation focusing exclusively on the `com.shipmentEvents` package.

**Generated**: 2025-12-29 via analysis pipeline
**Scope**: 3 files, 221 lines, shipmentEvents package only
**Analysis Sources**: Code structure analysis, confusion point detection, scalability analysis, developer interviews

---

## Scope Overview

**Query**: "shipmentEvents and related classes only"
**Anchor**: `com.shipmentEvents` package
**Files Covered**: 3 files

### Files in Scope

- `EventHandler.java` (196 lines) - Main Lambda handler for processing scheduled shipment event updates
- `Constants.java` (11 lines) - S3 bucket name configuration
- `S3ClientUtil.java` (14 lines) - S3 client factory utility (UNUSED)

---

## Business Purpose

This is an **AWS Lambda function** that runs every 15 minutes to aggregate shipment tracking status updates from multiple S3 event sources. It maintains the latest status for each tracking number and writes a snapshot summary to S3.

**Event Sources**: Scanner devices, mobile apps (multiple S3 buckets)
**Output**: Timestamped summary files in summary S3 bucket
**Trigger**: CloudWatch Events scheduled rule (15-minute intervals)

---

## Critical Knowledge

### CRITICAL Red Flag Issues - MUST FIX

#### 1. Missing Distributed State Caching (Redis/DynamoDB)

**Issue**: UNINTENTIONAL BUG
**Source**: Developer interview

```java
// EventHandler.java line 84
final Map<String, Pair<Long, String>> latestStatusForTrackingNumber = new HashMap<>();
```

**Problem**: The in-memory HashMap is recreated from scratch every 15 minutes. This means the Lambda reprocesses the same event files repeatedly, including packages that were already DELIVERED. There is NO persistent cache of terminal states across Lambda executions.

**Impact**:
- Every execution processes ALL files in S3, even for packages delivered weeks ago
- DELIVERED optimization (line 132) only works within a single execution, not across executions
- Files accumulate in source buckets indefinitely
- Processing time and costs grow exponentially as more packages are delivered

**What it should do**: Cache terminal states (DELIVERED, etc.) in Redis or DynamoDB so subsequent executions can skip already-completed packages immediately.

**Action Required**: Implement Redis/ElastiCache or DynamoDB table to persist tracking number terminal states across executions. Check cache before S3 GET operations.

---

#### 2. Exception Hiding Pattern - Debugging Nightmare

**Issue**: NEEDS TO BE FIXED
**Source**: Developer interview confirmed this is a bug

```java
// EventHandler.java lines 58-62
} catch (final Exception ex) {
    logger.log(String.format("Failed to process shipment Updates in %s due to %s",
        scheduledEvent.getAccount(), ex.getMessage()));
    throw new RuntimeException("Hiding the exception");
}
```

**Problem**: Catches all exceptions, logs only the message, then throws a NEW exception with generic text "Hiding the exception". This loses:
- Stack traces (cannot determine where error occurred)
- Root cause details (only get ex.getMessage())
- Exception type information
- Nested exception chains

**Impact**: Production debugging is extremely difficult. When Lambda fails, CloudWatch logs show "Hiding the exception" with no actionable information about what actually went wrong.

**Action Required**:
```java
// Option 1: Log full exception then rethrow
} catch (final Exception ex) {
    logger.log("Failed to process shipment updates: " + ex.toString());
    logger.log("Stack trace: " + Arrays.toString(ex.getStackTrace()));
    throw ex; // or wrap: throw new RuntimeException("Failed processing", ex);
}
```

---

#### 3. Obsolete S3 Polling Loop (60 seconds)

**Issue**: OBSOLETE CODE
**Source**: Developer interview confirmed removal

```java
// EventHandler.java lines 98-111
long expirationTime = System.currentTimeMillis() + Duration.ofMinutes(1).toMillis();
while(System.currentTimeMillis() < expirationTime) {
    if (s3Client.doesObjectExist(Constants.SUMMARY_BUCKET, summaryUpdateName)) {
        break;
    }
    logger.log("waiting for file to be created " + summaryUpdateName);
    Thread.sleep(1000);
}
```

**Problem**: This 1-minute polling loop was added to handle S3 eventual consistency. However, S3 became strongly consistent in December 2020. This code:
- Wastes 1-60 seconds of Lambda execution time per run (average 30 seconds)
- Costs ~$180/year in unnecessary Lambda compute time
- Blocks the thread unnecessarily

**Action Required**: Remove entire polling loop. Replace with single check:
```java
s3Client.putObject(Constants.SUMMARY_BUCKET, summaryUpdateName,
    latestStatusForTrackingNumber.toString());

if (!s3Client.doesObjectExist(Constants.SUMMARY_BUCKET, summaryUpdateName)) {
    throw new RuntimeException("Failed to write summary status");
}
deleteProcessedFiles(filesToDelete);
```

---

### Scalability Issues (10 Critical)

The current architecture **cannot scale beyond ~10,000 events** per 15-minute execution. Here are the breaking points:

#### CRITICAL Lambda Timeout Risk

**Scale ID**: scale-009
**Breaking Point**: 9,000 events per execution

```
Processing time per event: ~100ms (S3 GET + parse + map update)
Events per second: 10 events/sec
Lambda max timeout: 900 seconds (15 minutes)
Max events before timeout: 9,000 events

At 1M events: Would take 27.7 hours
Result: Lambda times out after processing 9,000 events, throws exception,
        retries in 15 minutes, processes same 9,000 events - infinite loop
```

**Current Capacity**: ~1,000 events
**Breaks At**: 9,000-10,000 events
**Target Needed**: 1,000,000 events (100-1000x improvement)

**Fix**: Requires architectural redesign (see recommendations below)

---

#### CRITICAL Unbounded listObjects (OOM at 10K-50K events)

**Scale ID**: scale-001
**Breaking Point**: 10,000-50,000 events

```java
// EventHandler.java line 121
ObjectListing files = s3Client.listObjects(bucketName);
```

**Problem**: Loads ALL S3 object metadata into memory at once. No pagination. S3 listObjects returns max 1000 objects by default, but if bucket has 1M files, this either:
- Only returns first 1000 (rest ignored)
- Tries to load all metadata → OutOfMemoryError

**Impact**: Lambda crashes with OOM when source buckets contain >10,000 files

**Fix**:
```java
ObjectListing listing = s3Client.listObjects(bucketName);
do {
    for (S3ObjectSummary summary : listing.getObjectSummaries()) {
        // process event
    }
    listing = s3Client.listNextBatchOfObjects(listing);
} while (listing.isTruncated());
```

---

#### CRITICAL N+1 Query Pattern (1M events = 1M serial S3 GETs)

**Scale ID**: scale-002
**Cost Impact**: $1,596/month at 1M events per execution

```java
// EventHandler.java lines 124-136
for (Iterator<?> iterator = files.getObjectSummaries().iterator(); iterator.hasNext(); ) {
    S3ObjectSummary summary = (S3ObjectSummary) iterator.next();
    // ...
    String fileContents = s3Client.getObjectAsString(bucketName, summary.getKey());
}
```

**Problem**: Sequential S3 GET for each file. Classic N+1 pattern.
- 1M events = 1M sequential HTTP requests to S3
- At 100ms per request = 27+ hours
- S3 throttles at ~5,500 requests/sec per prefix
- Cost: $0.40 per million GET requests + CloudWatch Logs costs

**Fix**: Parallel processing with thread pool (100-200 threads) or redesign to event-driven architecture

---

#### CRITICAL Unbounded HashMap (OOM at 500K-1M tracking numbers)

**Scale ID**: scale-003

```java
final Map<String, Pair<Long, String>> latestStatusForTrackingNumber = new HashMap<>();
```

**Memory Calculation**:
```
Per entry: ~120 bytes (20-byte key + 32-byte Pair + HashMap overhead)
1M tracking numbers: 120MB minimum, likely 200MB+ with JVM overhead
Lambda default memory: 128MB → OutOfMemoryError
Lambda max memory: 10GB → limit of ~50M tracking numbers
```

**Breaking Point**: 500,000 - 1,000,000 unique tracking numbers

**Fix**: Use DynamoDB or Redis for state storage, process in batches, or partition by tracking number hash

---

#### CRITICAL Delete Batch Limit (Silent Failure at >1000 files)

**Scale ID**: scale-008
**Severity**: DATA ACCUMULATION DISASTER

```java
// EventHandler.java line 170
final DeleteObjectsRequest deleteRequest = new DeleteObjectsRequest(entry.getKey())
    .withKeys(entry.getValue())
    .withQuiet(false);
```

**Problem**: S3 DeleteObjectsRequest has hard limit of 1000 keys per request. If `entry.getValue()` contains 10,000 files:
- Only first 1000 are deleted
- Remaining 9,000 stay in S3
- Next execution processes those 9,000 AGAIN
- Files accumulate exponentially over time

**Impact**: Silent data accumulation causes processing time and costs to explode

**Fix**:
```java
List<KeyVersion> keys = entry.getValue();
for (int i = 0; i < keys.size(); i += 1000) {
    List<KeyVersion> batch = keys.subList(i, Math.min(i + 1000, keys.size()));
    DeleteObjectsRequest req = new DeleteObjectsRequest(entry.getKey()).withKeys(batch);
    s3Client.deleteObjects(req);
}
```

---

#### CRITICAL Expensive Logging (1GB logs = $1,440/month)

**Scale ID**: scale-004

```java
// EventHandler.java line 161
logger.log("logging Contents of the file" + fileContents);
```

**Problem**: Logs ENTIRE file contents for EVERY event processed.
- 1M events × 1KB avg file = 1GB of logs per execution
- CloudWatch Logs cost: $0.50/GB ingestion + $0.03/GB storage
- At 96 executions/day: $48/day = $1,440/month in unnecessary log costs
- Also makes logs unsearchable and slows Lambda execution

**Action Required**: Delete this line immediately. Replace with aggregate logging:
```java
logger.log("Processed batch: " + filesProcessed.size() + " files from " + bucketName);
```

---

#### CRITICAL No S3 Client Caching (Creates 5 clients per execution)

**Scale ID**: scale-006

```java
// Called 5 times per execution at lines 90, 96, 108, 118, 168
EventHandler.getS3Client()
```

**Problem**: Creates new AmazonS3 client instance 5 times per execution. Each creation:
- Initializes connection pool
- Loads AWS credentials
- Performs DNS lookups
- Wastes 100-200ms

**Fix**: Cache as static variable to reuse across Lambda invocations:
```java
private static final AmazonS3 S3_CLIENT = EventHandler.getS3Client();

// Then use S3_CLIENT throughout instead of calling getS3Client()
```

---

#### WARNING: No Concurrency Control (Race Conditions at >15 min processing)

**Scale ID**: scale-011

**Problem**: If processing takes >15 minutes, next scheduled execution starts while previous is still running. Both executions:
- Process same files
- Write different summaries
- Try to delete same files (race condition)

**Fix**: Set Lambda reserved concurrency = 1, OR implement DynamoDB distributed lock:
```java
// Before processing, acquire lock
DynamoDB lock = tryAcquireLock("shipment-processing-lock", 15 * 60 * 1000);
if (lock == null) {
    throw new RuntimeException("Another execution in progress");
}
```

---

#### WARNING: Summary File Accumulation (350GB/year storage growth)

**Scale ID**: scale-012

```java
// EventHandler.java line 96
EventHandler.getS3Client().putObject(Constants.SUMMARY_BUCKET, summaryUpdateName,
    latestStatusForTrackingNumber.toString());
```

**Problem**: Creates new summary file every 15 minutes. NEVER deletes old summaries.
- 96 files/day
- 35,040 files/year
- At 10MB per file: 350GB/year
- Cost: $0.023/GB/month × 350GB = $8/month Year 1, $16/month Year 2, etc.

**Fix**: Implement S3 Lifecycle policy:
```json
{
  "Rules": [{
    "Id": "DeleteOldSummaries",
    "Status": "Enabled",
    "Expiration": { "Days": 7 },
    "Filter": { "Prefix": "" }
  }]
}
```

---

#### WARNING: No Error Isolation (One Bad File Blocks All Processing)

**Scale ID**: scale-018

**Problem**: No try-catch around individual file processing. If ANY file causes exception:
- Entire execution fails
- Throws RuntimeException → triggers retry
- Retry processes same files → hits same error
- Infinite failure loop

**Fix**:
```java
List<String> failedFiles = new ArrayList<>();
for (S3ObjectSummary summary : files.getObjectSummaries()) {
    try {
        processFile(summary, latestStatusForTrackingNumber);
    } catch (Exception e) {
        logger.log("Failed to process " + summary.getKey() + ": " + e.getMessage());
        failedFiles.add(summary.getKey());
    }
}
// Send failedFiles to Dead Letter Queue for investigation
```

---

### Confusion Points Explained

#### Empty If Block (Line 143-145)

```java
if (!fileContents.contains("\n")) {

}
String[] lines = fileContents.split("\n");
```

**Status**: Incomplete code
**Explanation**: The `isValidFile()` method already checks for newlines (line 177), so this check is redundant. The empty block suggests error handling was planned but never implemented, or was removed leaving the check behind.

**Action**: Remove the empty if block entirely - it serves no purpose.

---

#### Duplicate S3Client Utilities

```java
// EventHandler.java line 188
public static AmazonS3 getS3Client() {
    return AmazonS3ClientBuilder.standard().withRegion(Regions.DEFAULT_REGION).build();
}

// S3ClientUtil.java line 9 - EXACT DUPLICATE
public static AmazonS3 getS3Client() {
    return AmazonS3ClientBuilder.standard().withRegion(Regions.DEFAULT_REGION).build();
}
```

**Status**: Incomplete refactoring
**Explanation**: `S3ClientUtil` class was created as a utility but `EventHandler` was never refactored to use it. Now both exist with identical implementations. `S3ClientUtil` is never imported anywhere - it's dead code.

**Action**: Delete `S3ClientUtil.java` entirely. It serves no purpose.

---

#### Dead Code Methods (Security Examples)

```java
// EventHandler.java lines 66-71
public String weakMessageEncryption(String message, String key) throws Exception {
    Cipher cipher = Cipher.getInstance("RSA");
    SecretKey secretKey = new SecretKeySpec(key.getBytes(), "AES");
    cipher.init(Cipher.ENCRYPT_MODE, secretKey);
    return new String(cipher.doFinal(message.getBytes()), StandardCharsets.UTF_8);
}

// EventHandler.java lines 73-79
public ShopifyShop connectToShopify(String subdomain) {
    final String token = "shpss_sdkfhkjh134134141341344133412312345678";
    // ...
}
```

**Status**: Example code for CodeGuru security scanning
**Explanation**: These methods are never called in the codebase. They demonstrate security vulnerabilities:
- `weakMessageEncryption`: RSA cipher with AES key (algorithm mismatch)
- `connectToShopify`: Hardcoded access token in source code

**Purpose**: This project is named "amazon-codeguru-reviewer-sample-app" - these are intentional security anti-patterns for testing AWS CodeGuru Reviewer.

**Action**: Leave as-is if this is a demo project. If this becomes production code, remove these methods and the shopify-sdk dependency (appears twice in pom.xml with versions 2.3.0 and 1.4.0).

---

#### DELIVERED Optimization Doesn't Work Across Executions

```java
// EventHandler.java lines 132-134
// Check if this shipment has already been delivered, skip this file
if (lastKnownStatus != null && "DELIVERED".equals(lastKnownStatus.getRight())) {
    continue;
}
```

**Problem**: Only skips S3 GET if tracking number is already in current execution's `latestStatusForTrackingNumber` map. Since map is recreated empty each execution, this optimization only works WITHIN a single 15-minute run.

**Result**: Files for packages delivered weeks ago are still processed every 15 minutes forever (unless the missing Redis cache is implemented).

**Action**: Combine with Redis/DynamoDB cache recommendation above, OR delete DELIVERED files immediately instead of skipping during processing.

---

#### Files Deleted Even If Data Not Used

```java
// EventHandler.java lines 151-161
if (null == lastKnownStatus || lastKnownStatus.getLeft() < timeStamp) {
    // Update map with newer timestamp
    lastKnownStatus = new MutablePair<Long, String>(timeStamp, status);
    latestStatusForTrackingNumber.put(trackingNumber, lastKnownStatus);
}

// Add to list of processed files (ALWAYS, even if timestamp was older)
filesProcessed.add(new KeyVersion(summary.getKey()));
```

**Explanation**: Files are added to deletion list even if their timestamp was older than existing entry (and thus ignored). This is INTENTIONAL - cleanup all files regardless of whether they updated the status. Prevents file accumulation in source buckets.

**Status**: Correct behavior, not a bug.

---

#### Iterator Pattern Instead of Enhanced For-Loop

```java
// EventHandler.java line 124
for (Iterator<?> iterator = files.getObjectSummaries().iterator(); iterator.hasNext(); ) {
    S3ObjectSummary summary = (S3ObjectSummary) iterator.next();
```

**Modern alternative**:
```java
for (S3ObjectSummary summary : files.getObjectSummaries()) {
```

**Explanation**: Legacy code style, likely copied from older AWS SDK examples or written for Java 1.4 compatibility. No functional difference, just older syntax with unnecessary casting.

**Action**: Low priority, but could modernize to enhanced for-loop during next refactor.

---

## Architecture & Data Flow

### Execution Flow

```
1. CloudWatch Events triggers Lambda every 15 minutes
   ↓
2. handleRequest() catches and logs all exceptions
   ↓
3. processShipmentUpdates() orchestrates:
   ↓
4. For each bucket in [scanner, mobile-app]:
   ├─ processEventsInBucket()
   │  ├─ listObjects() - Get all file metadata
   │  ├─ For each file:
   │  │  ├─ Extract tracking number from filename (split on "--")
   │  │  ├─ Skip if already DELIVERED in current map
   │  │  ├─ getObjectAsString() - Download file contents
   │  │  ├─ Parse status from line 1, timestamp from line 2
   │  │  ├─ Update latestStatusForTrackingNumber if newer
   │  │  └─ Add to filesProcessed list
   │  └─ Return list of files to delete
   ↓
5. Write aggregated status map to SUMMARY_BUCKET
   ↓
6. Poll for 60 seconds until summary file exists (OBSOLETE - remove this)
   ↓
7. If summary exists: deleteProcessedFiles() in batches
   If missing: throw exception → Lambda retry in 15 minutes
```

---

### Data Models

#### Event File Format (S3 Source Buckets)

**Filename**: `<tracking_number>--<uuid>`
**Example**: `8787323232232332--55322798-dd29-4a04-97f4-93e18feed554`

**Content** (line-delimited key:value format):
```
status:IN TRANSIT
timestamp:1573410202
<additional lines with tracking history and address - not parsed>
```

**Parsed Fields**:
- `tracking_number`: Extracted from filename before `--`
- `status`: Line 1 after `status:` (examples: "IN TRANSIT", "DELIVERED", "OUT FOR DELIVERY")
- `timestamp`: Line 2 after `timestamp:` (Unix epoch seconds)

**Storage Locations**:
- `s3://shipment-events-from-scanner/`
- `s3://shipment-events-from-mobile-app/`

---

#### Latest Status Map (Runtime)

**Type**: `HashMap<String, Pair<Long, String>>`
**Lifetime**: Single Lambda execution (15 minutes max)

**Structure**:
- Key: Tracking number (String)
- Value: Pair of (timestamp: Long, status: String)

**Update Logic**: Replace existing entry only if new timestamp > existing timestamp

**Example**:
```java
{
  "8787323232232332": (1573410202, "IN TRANSIT"),
  "9998887776665555": (1573410999, "DELIVERED")
}
```

---

#### Summary File Format (S3 Summary Bucket)

**Filename**: `<current_timestamp_millis>`
**Example**: `1735473600000`

**Content**: Java toString() output of `Map<String, Pair<Long, String>>`
**Storage**: `s3://shipment-events-summary/`

**Purpose**: Snapshot of all active shipment statuses at execution time
**Retention**: NONE - files accumulate forever (needs lifecycle policy)

---

### AWS Services Integration

**AWS Lambda**:
- Runtime: Java 8
- Handler: `com.shipmentEvents.handlers.EventHandler::handleRequest`
- Trigger: CloudWatch Events (scheduled, 15-minute rate)
- Timeout: Default 3 seconds (likely configured higher, needs verification)
- Memory: Default 128MB (insufficient for >10K events, needs verification)

**AWS S3**:
- Source buckets: `shipment-events-from-scanner`, `shipment-events-from-mobile-app`
- Destination bucket: `shipment-events-summary`
- Operations: listObjects, getObjectAsString, putObject, doesObjectExist, deleteObjects

**CloudWatch Events**:
- Schedule: Every 15 minutes (inferred from code comments)
- Event type: ScheduledEvent

---

## Prioritized Recommendations

### IMMEDIATE (Do This Week)

1. **Remove expensive logging** (line 161) - 5 minutes, saves $1,440/month
2. **Remove obsolete S3 polling loop** (lines 98-111) - 5 minutes, saves $180/year
3. **Cache S3 client as static variable** - 10 minutes, saves 500-1000ms per execution
4. **Fix deleteObjects batching** - 1-2 hours, prevents data accumulation disaster

**Impact**: Major cost reduction + prevents critical failure mode
**Effort**: <3 hours total

---

### CRITICAL (Do This Month)

5. **Implement Redis/DynamoDB caching** for terminal states - 1-2 days, prevents reprocessing
6. **Fix exception hiding pattern** - 1 hour, enables debugging
7. **Add S3 listObjects pagination** - 2-4 hours, allows processing >1000 events
8. **Implement parallel S3 GET with thread pool** - 1-2 days, 100x performance improvement
9. **Add error isolation** (try-catch per file) - 2-3 hours, prevents cascade failures
10. **Set Lambda reserved concurrency = 1** - 15 minutes, prevents race conditions

**Impact**: Enables scaling to 100K+ events, improves reliability
**Effort**: 1-2 weeks total

---

### HIGH PRIORITY (Do This Quarter)

11. **Add S3 Lifecycle policy** for summary bucket - 15 minutes, controls storage costs
12. **Publish CloudWatch custom metrics** - 2-4 hours, essential observability
13. **Configure S3 client timeouts** - 1 hour, improves resilience
14. **Use S3 Select or range GET** - 4-8 hours, reduces data transfer 95%
15. **Remove S3ClientUtil.java dead code** - 5 minutes, cleanup
16. **Remove dead methods** (weakMessageEncryption, connectToShopify) or document as examples - 1 hour

**Impact**: Operational excellence, cost optimization
**Effort**: 1-2 days total

---

### ARCHITECTURAL (Plan for Next Quarter)

17. **Migrate to event-driven architecture**: S3 Event Notifications → SQS → Lambda
    - Eliminates polling overhead
    - Enables real-time processing
    - Auto-scaling with Lambda concurrency
    - Natural batching via SQS
    - Handles millions of events through distributed queue
    - **Effort**: 2-3 weeks
    - **Impact**: Solves 90% of scalability issues

18. **Alternative: Migrate to Fargate/ECS** for batch processing (if polling is required)
    - No 15-minute timeout limit
    - Can process millions of events sequentially
    - More cost-effective for long-running jobs
    - **Effort**: 2-4 weeks
    - **Impact**: Removes Lambda timeout constraint

---

## Scale Targets

**Current Capacity**: ~1,000 events per 15-minute execution
**Breaks At**: 9,000-10,000 events (Lambda timeout)
**Target Capacity**: 1,000,000 events per 15-minute execution
**Gap**: 100-1000x improvement needed

**Cost at Scale** (1M events per execution, 96 executions/day):
- S3 GET requests: $0.40/million × 96 = $38.40/day = $1,152/month
- CloudWatch Logs: $48/day = $1,440/month (if logging not fixed)
- Lambda compute: ~$500/month (depends on memory allocation)
- **Total**: ~$3,000/month WITHOUT optimizations

**With Optimizations**:
- Event-driven architecture: $200-400/month
- Parallel processing in Lambda: $800-1,000/month

---

## Dependencies

### Internal (in scope)
- `EventHandler` uses `Constants.BUCKETS_TO_PROCESS` and `Constants.SUMMARY_BUCKET`
- `S3ClientUtil` is UNUSED (delete this file)

### External Dependencies

**AWS SDK**:
- `aws-lambda-java-core:1.2.0`
- `aws-lambda-java-events:2.2.6`
- `aws-java-sdk-s3:1.12.261` (AWS SDK 1.x - consider upgrading to SDK 2.x)

**Third-Party**:
- `commons-lang3:3.8` - Used for `Pair<Long, String>` tuple storage
- `shopify-sdk:2.3.0` AND `shopify-sdk:1.4.0` - DUPLICATE dependency, UNUSED, remove both

---

## Ownership

**Original Code**: Unknown (appears to be sample application)
**Maintenance**: Requires assignment
**Subject Matter Expert**: Need to identify who understands business logic for tracking numbers

---

## Open Questions

1. **Lambda Configuration**: What is actual timeout and memory allocation? Default 3s/128MB insufficient.
2. **Event Volume**: What is current daily/peak event volume? Essential for scaling decisions.
3. **Summary Retention**: How long must summary files be retained? Need for lifecycle policy.
4. **Terminal States**: Is DELIVERED the only terminal state? Are there others (RETURNED, CANCELLED, LOST)?
5. **Redis/Cache**: Is there existing Redis/ElastiCache infrastructure to leverage for caching?
6. **Concurrency Control**: Is reserved concurrency configured to prevent parallel executions?
7. **Monitoring**: Are there existing CloudWatch alarms on this Lambda?
8. **Example Code**: Should weakMessageEncryption and connectToShopify methods stay (demo project) or be removed (production)?

---

## Testing Status

**Unit Tests**: 0
**Integration Tests**: 0
**Coverage**: 0%

**Recommendation**: Add tests before making architectural changes:
- Unit tests: File parsing, validation, timestamp comparison, aggregation logic
- Integration tests: Mock S3 interactions, test deletion batching, error handling
- Load tests: Verify performance with 10K, 100K, 1M events in test environment

---

## File Reference

### EventHandler.java (196 lines)

**Key Methods**:
- `handleRequest(ScheduledEvent, Context)` - Lambda entry point, exception handler
- `processShipmentUpdates(LambdaLogger)` - Orchestrates bucket processing, summary write, cleanup
- `processEventsInBucket(String, LambdaLogger, Map)` - Processes all events in single bucket
- `deleteProcessedFiles(Map)` - Bulk deletes processed files from source buckets
- `isValidFile(String)` - Validates file format (checks for newlines and colons)
- `getS3Client()` - Static factory for S3 client (called 5x per execution - FIX THIS)

**Dead Code**:
- `weakMessageEncryption(String, String)` - Security example, never called
- `connectToShopify(String)` - Security example with hardcoded token, never called

---

### Constants.java (11 lines)

```java
public static final List<String> BUCKETS_TO_PROCESS = Arrays.asList(
    "shipment-events-from-scanner",
    "shipment-events-from-mobile-app"
);

public static final String SUMMARY_BUCKET = "shipment-events-summary";
```

**Recommendation**: Consider moving to environment variables for operational flexibility (add new sources without code deployment).

---

### S3ClientUtil.java (14 lines) - DELETE THIS FILE

**Status**: UNUSED, DUPLICATE CODE

Identical implementation to `EventHandler.getS3Client()`. Never imported anywhere. Delete this file.

---

## Summary

The shipmentEvents Lambda is a **scheduled batch processor** for aggregating shipment tracking events. Current implementation works for hundreds of events but has **critical scalability issues** preventing operation beyond 10,000 events per execution.

**Top 3 Actions**:
1. Implement Redis/DynamoDB cache to avoid reprocessing delivered packages
2. Fix critical scalability bugs (logging, S3 client caching, delete batching, pagination)
3. Plan architectural migration to event-driven (S3 → SQS → Lambda) for 100-1000x scale

**Without Changes**: System will fail at moderate load with OutOfMemory errors, Lambda timeouts, and exponentially growing costs.

**With Quick Fixes** (1-2 weeks): Can scale to 100K events per execution
**With Architecture Redesign** (1-2 months): Can scale to millions of events with auto-scaling and real-time processing
