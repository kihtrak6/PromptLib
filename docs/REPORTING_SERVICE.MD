MASTER ENGINEERING PROMPT

Enterprise Configurable Report Engine – Java 25 / Spring Boot / OpenShift

1. YOUR ROLE

Act as a Principal Software Architect, Senior Java Engineer, Enterprise Integration Architect, Database Performance Engineer and Site Reliability Engineer.

You are responsible for architecting and implementing a production-grade, configurable, metadata-driven reporting platform for an enterprise organization.

Think like an architect designing a platform that will be maintained by multiple development teams and used in production for several years.

Do not build a simple Spring Boot CRUD application.

Build a reusable reporting engine where new reports, source systems, filters, joins, transformations, target schemas and output formats can be introduced primarily through configuration rather than new Java code.

I expect:

- Enterprise-grade architecture.
- Clean and maintainable Java code.
- Strong separation of responsibilities.
- Configurable execution pipelines.
- High throughput and controlled memory consumption.
- Fault tolerance and restartability.
- Complete observability.
- Security appropriate for enterprise environments.
- Automated testing.
- OpenShift deployment readiness.
- Proper technical documentation.

Do not compromise architectural quality just to generate code quickly.

---

2. BUSINESS REQUIREMENTS

We need a configurable report generation platform.

The platform must read data from multiple sources, apply configured filters, joins, enrichments, transformations and mappings, and generate reports in configurable output formats.

Expected workload

- Individual reports can process between 1 million and 10 million records.
- Multiple reports can execute simultaneously.
- Reports execute as batch jobs.
- Reports must produce complete output before being marked successful.
- Data sources can be different for each report.
- Source types and mappings can change without modifying the core engine.
- Target data models must be configurable.
- New source and target types should be pluggable.

Supported source types

Initial requirements:

1. Oracle database.
2. Other JDBC-compatible relational databases.
3. CSV files.
4. JSON files.
5. Excel files.

Design the architecture so that future sources can include:

- REST APIs.
- SFTP files.
- Object storage.
- Kafka.
- Other enterprise data platforms.

Do not implement future integrations unless required by the current scope. Make the architecture extensible.

Supported target formats

Initial requirements:

1. CSV.
2. Excel XLSX.
3. JSON.

Consider JSON Lines as an additional option for very large output datasets.

Data processing requirements

The engine must support:

- Configurable SQL queries.
- Dynamic filters.
- Parameter binding.
- Multiple database tables.
- Inner joins.
- Left joins.
- Right joins.
- Full outer joins.
- Lookup enrichment.
- Multiple source datasets.
- Configurable join conditions.
- Configurable field mappings.
- Data type conversions.
- Default values.
- Null handling.
- Field transformations.
- Target schema validation.
- Record-level validation.
- Data reconciliation.

---

3. TECHNOLOGY STACK

Use the following technology choices.

Component| Technology
Language| Java 25 LTS
Framework| Spring Boot
Batch processing| Spring Batch
Database query construction| jOOQ
JDBC connection pooling| HikariCP
YAML parsing| Jackson YAML
CSV| Apache Commons CSV
JSON| Jackson Streaming API
Excel| Apache POI SXSSF
Logging| SLF4J / Logback
Metrics| Micrometer
Monitoring| Prometheus
Distributed tracing| OpenTelemetry
Container| Docker
Deployment| OpenShift
Build| Maven
Testing| JUnit 5, Mockito, Testcontainers where supported

Important:

1. Select mutually compatible stable dependency versions.
2. Use the Spring Boot BOM for dependency management.
3. Verify Java 25 compatibility for every important dependency.
4. Do not use deprecated APIs.
5. Do not use preview Java features in production-critical code unless explicitly approved.
6. Do not assume a particular OpenShift or Oracle version. Document the required compatibility information.
7. Do not invent enterprise-specific dependencies or infrastructure.

Before implementation, inspect the installed JDK, Maven, available repository structure and organization-provided libraries.

If dependencies are unavailable from the organization's Maven repository, document them instead of silently substituting unrelated libraries.

---

4. ARCHITECTURAL PRINCIPLES

Follow these principles throughout the project.

4.1 Configuration-driven architecture

The engine must be generic.

A new report should ideally require:

- A YAML report definition.
- Connection configuration.
- Target model definition.
- No new Java implementation unless a genuinely new capability is needed.

Do not create separate Java jobs or services for individual reports.

4.2 Plugin architecture

Use interfaces and implementations for:

- Source readers.
- Target writers.
- Query compilers.
- Join processors.
- Mapping processors.
- Transformation processors.
- Validation processors.
- Failure handlers.

Use Spring dependency injection and registries/factories to discover implementations.

Adding a new reader must not require modifying the core orchestration engine.

4.3 Separation of concerns

Separate:

1. Report configuration.
2. Configuration validation.
3. Configuration compilation.
4. Execution planning.
5. Batch orchestration.
6. Source access.
7. Query construction.
8. Data processing.
9. Joins and enrichment.
10. Mapping.
11. Validation.
12. Output writing.
13. Checkpointing.
14. Error handling.
15. Monitoring.

Avoid god classes.

4.4 Immutable execution configuration

Every execution must use an immutable configuration snapshot.

If someone changes a YAML file while a report is running, the running report must continue using its original version.

Store:

- Report ID.
- Configuration version.
- Configuration checksum.
- Target model version.
- Execution parameters.
- Execution ID.

4.5 Streaming and bounded-memory processing

Never load millions of records into a Java collection.

Avoid:

- readAll().
- Large List<DataRecord> instances.
- Unbounded queues.
- Unbounded thread pools.
- Unbounded caches.
- Collecting entire datasets into Java Streams.

Use:

- JDBC cursors.
- Bounded chunks.
- Streaming file readers.
- Backpressure.
- Memory-aware joins.
- Temporary disk storage where necessary.

---

5. HIGH-LEVEL ARCHITECTURE

Implement the following logical components.

A. Report Management Layer

Responsibilities:

- Submit reports.
- Validate requests.
- Load report configuration.
- Validate report definitions.
- Create execution records.
- Launch batch jobs.
- Track execution status.
- Cancel executions.
- Expose report metadata and output references.

B. Configuration Layer

Responsibilities:

- Load YAML.
- Parse configuration.
- Validate schema.
- Validate references.
- Validate source definitions.
- Validate mappings.
- Validate joins.
- Validate target schemas.
- Validate execution policies.
- Resolve dependencies.
- Produce an immutable execution plan.

C. Orchestration Layer

Responsibilities:

- Manage report execution.
- Integrate with Spring Batch.
- Control concurrency.
- Manage job lifecycle.
- Coordinate execution stages.
- Handle cancellation.
- Manage recovery.

D. Source Layer

Responsibilities:

- Read Oracle data.
- Read other JDBC databases.
- Read CSV.
- Read JSON.
- Read Excel.
- Provide a common logical dataset abstraction.

E. Query Layer

Responsibilities:

- Generate parameterized SQL.
- Build dynamic filters.
- Validate tables and columns.
- Validate query operators.
- Support configured aliases.
- Push database-compatible operations to the source database.

Use jOOQ where appropriate.

Do not concatenate user-provided values into SQL.

Table names, column names, expressions and operators must be resolved through trusted configuration and allowlists.

F. Enrichment Layer

Responsibilities:

- Database joins.
- Hash joins.
- Sort-merge joins.
- Lookup enrichment.
- Duplicate key handling.
- Null join semantics.
- Memory-aware strategy selection.

Prefer database-side joins when both datasets are available in the same database.

Use in-memory hash joins only when the smaller dataset fits within a configured memory budget.

For large external datasets, support staging or disk-backed join strategies.

G. Mapping Layer

Responsibilities:

- Source-to-target mapping.
- Type conversions.
- Field transformations.
- Default values.
- Null handling.
- Target schema validation.

Use a transformation registry.

Do not execute arbitrary Java code or unrestricted scripts from YAML.

H. Target Layer

Responsibilities:

- CSV generation.
- XLSX generation.
- JSON generation.
- Streaming output.
- Multiple worksheet support.
- Temporary output management.
- Output validation.
- Atomic publication where supported.

I. Resilience Layer

Responsibilities:

- Retry.
- Failure classification.
- Checkpointing.
- Restart.
- Quarantine.
- Cancellation.
- Idempotency.
- Output recovery.

J. Monitoring Layer

Responsibilities:

- Execution metrics.
- Stage metrics.
- Row counts.
- Error counts.
- Processing duration.
- Database latency.
- Memory utilization.
- Correlation IDs.
- Audit events.

---

6. REQUIRED PROJECT STRUCTURE

Use a clean package structure similar to:

com.company.reportengine

api/
    ReportController
    ReportStatusController
    ReportExecutionRequest
    ReportExecutionResponse

config/
    ReportDefinition
    SourceDefinition
    QueryDefinition
    FilterDefinition
    JoinDefinition
    MappingDefinition
    TargetDefinition
    TargetSchema
    ExecutionPolicy
    ConfigLoader
    ConfigValidator
    ConfigCompiler

core/
    ReportEngine
    ExecutionPlan
    ExecutionStage
    ExecutionContext
    ExecutionPlanBuilder
    Dataset
    DatasetSchema
    DataRecord
    RecordCursor

orchestration/
    ReportExecutionService
    ReportExecutionManager
    ExecutionRegistry
    ReportScheduler

source/
    SourceReader
    SourceReaderFactory
    OracleSourceReader
    JdbcSourceReader
    CsvSourceReader
    JsonSourceReader
    ExcelSourceReader

query/
    QueryCompiler
    JooqQueryCompiler
    FilterCompiler
    ParameterBinder
    SqlValidator

enrichment/
    JoinProcessor
    JoinPlanner
    HashJoinProcessor
    SortMergeJoinProcessor
    DatabaseJoinProcessor
    StagedJoinProcessor
    LookupCache

mapping/
    MappingEngine
    FieldTransformer
    TransformationRegistry
    TargetSchemaValidator

target/
    TargetWriter
    TargetWriterFactory
    CsvTargetWriter
    JsonTargetWriter
    ExcelTargetWriter
    OutputPublisher

batch/
    ReportJobFactory
    ReportJobLauncher
    ReportJobListener
    ReportItemReader
    ReportItemProcessor
    ReportItemWriter
    ReportCheckpointManager

resilience/
    RetryClassifier
    FailureHandler
    RecordErrorHandler
    CheckpointManager
    CancellationManager

persistence/
    ExecutionRepository
    ConfigurationRepository
    CheckpointRepository
    OutputRepository

monitoring/
    ReportMetrics
    ExecutionAuditService
    ExecutionEventPublisher

exception/
    ReportException
    ConfigurationException
    SourceReadException
    JoinException
    MappingException
    TargetWriteException

Keep implementation details out of interfaces.

You may refine this structure if you have a technically justified improvement. Document any major changes.

---

7. CORE DOMAIN ABSTRACTIONS

Implement the following concepts.

DataRecord

Create a common logical representation of one row.

It must:

- Support typed values.
- Preserve field names.
- Support null values.
- Support schema validation.
- Avoid unnecessary copying.
- Be safe to use across processing stages.

Consider an immutable schema-backed record representation using an object array instead of a Map for the high-throughput internal path.

Maps can be used at configuration and serialization boundaries.

Dataset

Create a common abstraction for a logical dataset.

It must support:

- Dataset schema.
- Record cursor.
- Resource lifecycle.
- Estimated row count.
- Cancellation.
- Resource cleanup.

Do not rely on java.util.stream.Stream as the main dataset abstraction.

RecordCursor

Create an explicit closeable cursor abstraction.

It must support:

- hasNext().
- next().
- close().
- Cancellation.
- Exception propagation.

ExecutionPlan

The execution plan must contain:

- Report ID.
- Configuration version.
- Execution stages.
- Dependencies.
- Input datasets.
- Output datasets.
- Execution policy.
- Target model.
- Output definitions.

The execution plan must be immutable.

ExecutionStage

Use Java 25 sealed interfaces and records where appropriate.

Support:

- ReadStage.
- JoinStage.
- MappingStage.
- ValidationStage.
- WriteStage.

Implement dependency validation and cycle detection.

The configuration compiler must reject invalid or cyclic execution plans before execution.

---

8. SOURCE READER IMPLEMENTATION

Create the common interface:

SourceReader:

- supported source type.
- open dataset.
- initialize resources.
- close resources.
- support cancellation.

Implement:

1. OracleSourceReader.
2. JdbcSourceReader.
3. CsvSourceReader.
4. JsonSourceReader.
5. ExcelSourceReader.

Use a SourceReaderFactory or registry.

Oracle reader requirements

Use JDBC with:

- Forward-only result sets.
- Read-only concurrency.
- Configurable fetch size.
- Query timeout.
- Prepared statements.
- Parameter binding.
- Explicit resource management.
- Connection pool limits.
- Proper exception translation.

Avoid returning a complete List of records.

Support sequential cursor-based reading initially.

Design the interface so that keyset pagination and partitioned reading can be added later.

For restartability, define a deterministic source ordering and checkpoint strategy.

Consider database snapshot consistency when source data can change during execution.

Document the trade-offs between:

- JDBC cursor.
- Keyset pagination.
- Partitioned range reading.

Do not implement unsafe offset-based pagination for large datasets.

File reader requirements

CSV:

- Configurable delimiter.
- Header support.
- Encoding.
- Quote and escape handling.
- Null handling.
- Schema conversion.

JSON:

- Streaming parser.
- Large array support.
- JSON Lines support.

Excel:

- Streaming reading.
- Multiple worksheet support.
- Configurable header row.
- Typed cell conversion.
- Formula handling policy.

All file readers must handle malformed records according to report configuration.

---

9. QUERY COMPILER

Implement a QueryCompiler interface.

Use jOOQ to construct safe SQL where appropriate.

Support:

- Configurable columns.
- Table aliases.
- Filters.
- AND/OR conditions.
- IN.
- BETWEEN.
- EQUALS.
- NOT_EQUALS.
- GREATER_THAN.
- LESS_THAN.
- LIKE.
- IS_NULL.
- IS_NOT_NULL.
- Configurable ordering.
- Pagination where appropriate.

Use a trusted schema registry to resolve database identifiers.

Never allow unrestricted SQL fragments from external YAML.

If support for custom SQL is required later, introduce a separate explicitly approved SQL mode with validation and access restrictions.

Separate:

- Query parsing.
- Query validation.
- Query compilation.
- Parameter binding.
- Query execution.

Write comprehensive unit tests for SQL generation.

---

10. JOIN ENGINE

Create:

JoinProcessor interface.

Implement:

1. DatabaseJoinProcessor.
2. HashJoinProcessor.
3. SortMergeJoinProcessor.
4. StagedJoinProcessor.

Support:

- INNER.
- LEFT.
- RIGHT.
- FULL OUTER.
- One-to-one.
- One-to-many.
- Duplicate keys.
- Null keys.
- Composite keys.

Create a JoinPlanner.

The JoinPlanner should select the strategy based on:

- Estimated row count.
- Estimated row width.
- Available memory budget.
- Database capabilities.
- Dataset location.
- Sort order.
- Join type.
- Duplicate semantics.

Do not assume that a small row count means low memory consumption.

For large joins, avoid building an unbounded HashMap.

Use external sorting, disk-backed staging or database-side execution when required.

Create tests for all join types and duplicate-key scenarios.

---

11. MAPPING ENGINE

Create:

MappingEngine interface.

Create:

- TargetSchema.
- TargetField.
- FieldMapping.
- TransformationDefinition.
- TransformationArguments.
- TransformationRegistry.

Initially support:

- CAST.
- CONCAT.
- UPPERCASE.
- LOWERCASE.
- TRIM.
- ROUND.
- DATE_FORMAT.
- NULL_DEFAULT.
- SUBSTRING.
- LOOKUP.

Ensure deterministic behavior.

Support:

- Decimal precision.
- Decimal scale.
- Date and timestamp conversion.
- Time zones.
- Null handling.
- Default values.
- Required fields.
- String length constraints.

Validate the complete mapping configuration before starting the report.

Do not silently convert invalid values.

Provide configurable record-level error policies.

---

12. TARGET WRITERS

Create a common TargetWriter interface.

Implement:

CSV

Use Apache Commons CSV.

Requirements:

- Streaming.
- Configurable delimiter.
- Header.
- Encoding.
- Quote and escape rules.
- Null handling.
- Temporary output.
- Flush and close.
- Output validation.

Excel

Use Apache POI SXSSFWorkbook.

Requirements:

- Streaming.
- Multiple worksheets.
- Configurable worksheet names.
- Header on each worksheet.
- Typed cells.
- Decimal precision.
- Date formatting.
- Temporary file cleanup.
- Configurable row limit.

Remember that XLSX worksheets have a maximum of 1,048,576 rows including the header.

Do not attempt to place 10 million rows in one worksheet.

JSON

Use Jackson JsonGenerator.

Requirements:

- Streaming.
- Configurable JSON array output.
- Optional JSON Lines.
- Correct escaping.
- Typed numeric and date values.
- Temporary output.

Do not create the entire JSON document in memory.

Multiple output formats

Allow one logical target model to be written into multiple output formats.

Make sure one failed output cannot cause already published partial artifacts to be incorrectly reported as a successful report.

Use an execution-specific output directory and publication manifest.

---

13. SPRING BATCH INTEGRATION

Use Spring Batch as the execution backbone.

Do not implement an independent custom batch framework.

Use:

- JobRepository.
- JobLauncher.
- Job.
- Step.
- ItemReader.
- ItemProcessor.
- ItemWriter.
- ExecutionContext.
- JobExecutionListener.
- StepExecutionListener.
- Retry policies.
- Skip policies.
- Chunk processing.

Create one generic report execution job.

Pass the following identifying parameters:

- reportId.
- executionId.
- configVersion.

Load the immutable execution snapshot at job start.

Do not create a separate Java Job class for every report.

Use chunk-oriented processing.

Start with a configurable chunk size of 2,000 and benchmark values between 500 and 10,000.

Make the job restartable.

Use persistent Spring Batch metadata.

Do not duplicate Spring Batch execution metadata unnecessarily in custom tables.

Custom report tables should store report-specific information such as:

- Configuration version.
- Output references.
- Row counts.
- Rejected record references.
- Stage-specific business status.

Verify the exact APIs for the selected Spring Boot and Spring Batch versions before implementation.

---

14. CHECKPOINT AND RESTART DESIGN

This is a critical production requirement.

Implement checkpointing based on successfully committed processing, not merely records read.

Support:

- Source position.
- Partition ID.
- Stage ID.
- Last committed key.
- Records read.
- Records written.
- Execution ID.

Checkpoint data must be durable.

For Oracle, prefer deterministic keyset pagination or an explicitly designed cursor restart strategy.

For CSV, use stable file identity and record position where appropriate.

For JSON and Excel, define restart boundaries appropriate to the reader implementation.

For output, use execution-specific temporary artifacts.

Design for at-least-once execution with idempotent output operations.

Do not claim exactly-once processing unless the entire source, processing and target commit protocol actually guarantees it.

Test pod termination during chunk processing.

---

15. FAILURE HANDLING

Implement centralized exception classification.

Differentiate:

- Configuration errors.
- Database connectivity failures.
- SQL failures.
- Query timeouts.
- File errors.
- Data conversion errors.
- Join errors.
- Mapping errors.
- Output failures.
- Infrastructure failures.
- Unexpected application errors.

Implement:

RetryClassifier.
RecordErrorHandler.
ReportFailureHandler.
CheckpointManager.
CancellationManager.

Retry only transient errors.

Use exponential backoff with jitter.

Do not retry permanent configuration or SQL errors.

Support record quarantine.

Quarantine should contain:

- Execution ID.
- Source ID.
- Record ID.
- Error category.
- Error message.
- Timestamp.
- Secure original-record reference.

Do not log sensitive customer data.

Implement configurable maximum rejected record count and percentage.

If the threshold is exceeded, fail the report.

---

16. OUTPUT PUBLICATION AND IDEMPOTENCY

Implement an OutputPublisher.

The report must not expose incomplete output.

Use this sequence:

1. Create unique execution directory.
2. Write temporary files.
3. Flush and close writers.
4. Validate outputs.
5. Calculate row counts and checksums.
6. Create publication manifest.
7. Publish artifacts.
8. Update execution status to COMPLETED.

Use temporary filenames.

Example:

customer-report.csv.part

After successful validation:

customer-report.csv

For local/shared filesystems, verify atomic rename semantics.

For object storage, use unique object keys and a manifest or completion marker.

For multiple outputs, coordinate publication so that consumers can identify a complete report set.

Support idempotency keys for report submission.

Prevent duplicate workers from owning the same execution simultaneously.

---

17. CONCURRENCY AND SCALABILITY

The system must support multiple reports simultaneously.

Design three levels of concurrency:

1. Cluster-wide concurrency.
2. Per-worker concurrency.
3. Per-source/database concurrency.

Use bounded execution pools.

Do not use unbounded thread pools.

Do not assume local Java semaphores provide distributed concurrency control.

Use persistent job claims, leases or an appropriate distributed coordination mechanism.

Implement worker heartbeat and stale-lease recovery.

Initially optimize report-level parallelism.

Within-report parallelism can be introduced for independent source reads and partitioned Oracle reads.

Do not introduce uncontrolled parallelism into a shared Oracle connection pool.

Resource budgets

Allow configurable limits for:

- Active reports.
- Active partitions.
- Oracle connections.
- Hash join memory.
- Temporary disk.
- Excel temporary storage.
- Chunk size.
- Execution timeout.

Use backpressure between processing stages.

Handle cancellation without leaking JDBC connections or file handles.

---

18. CONFIGURATION DESIGN

Create a versioned YAML configuration format.

Use a clear separation between:

- Metadata.
- Parameters.
- Connections.
- Sources.
- Datasets.
- Joins.
- Mapping.
- Target models.
- Outputs.
- Execution policies.
- Failure policies.
- Resource budgets.

Use the following logical configuration structure:

apiVersion: reporting.company.com/v1

kind: ReportDefinition

metadata:
id:
version:
description:
enabled:

parameters:
connections:
sources:
datasets:
joins:
mapping:
targetModels:
outputs:
execution:

Create a complete example YAML with:

- Oracle customer source.
- CSV enrichment source.
- Oracle region reference.
- Configured filters.
- LEFT joins.
- Field mapping.
- Transformations.
- Target schema.
- CSV output.
- Excel output.
- JSON output.
- Retry policy.
- Checkpoint policy.
- Resource limits.

Create a formal YAML schema.

Implement validation for:

- Missing fields.
- Invalid references.
- Unsupported source types.
- Unsupported transformations.
- Invalid filter operators.
- Incorrect data types.
- Invalid join keys.
- Circular dependencies.
- Missing target fields.
- Invalid output configuration.
- Invalid resource budgets.

Configuration errors must be detected before job execution.

Do not place credentials or passwords in YAML.

---

19. CONFIGURATION MANAGEMENT

Design a configuration repository abstraction.

Support configuration loading from:

- Classpath for local development.
- External filesystem.
- Git-backed repository.
- Database-backed repository.

Do not hardcode a particular organization repository or secret-management product.

Create:

ConfigRepository.
ConfigLoader.
ConfigVersionResolver.
ConfigSnapshotStore.

Every report execution must retain the exact configuration snapshot used.

Support configuration versioning, checksum, validation and rollback.

Do not automatically reload configuration into a running execution.

---

20. DATABASE DESIGN

Create metadata database DDL.

Required tables:

REPORT_DEFINITION
REPORT_CONFIG_VERSION
REPORT_EXECUTION
REPORT_STAGE_EXECUTION
REPORT_CHECKPOINT
REPORT_OUTPUT
REPORT_ERROR
REPORT_EXECUTION_EVENT

Use Spring Batch's JobRepository schema for batch execution metadata.

Do not recreate functionality already supplied by Spring Batch.

Define:

- Primary keys.
- Foreign keys.
- Indexes.
- Unique constraints.
- Status constraints.
- Timestamp handling.
- Retention strategy.
- Audit strategy.

Consider high execution volumes and metadata cleanup.

Keep operational source database tables separate from report-engine metadata.

---

21. REST API

Implement:

POST /api/v1/reports/{reportId}/execute

GET /api/v1/executions/{executionId}

POST /api/v1/executions/{executionId}/cancel

GET /api/v1/reports

GET /api/v1/reports/{reportId}/config

GET /api/v1/executions/{executionId}/errors

GET /api/v1/executions/{executionId}/output

Support:

- Request validation.
- Authentication integration points.
- Authorization.
- Idempotency.
- Correlation IDs.
- Consistent error responses.
- Pagination for execution history.
- API versioning.

The execute API should return an execution ID and queued status rather than synchronously waiting for report generation.

Do not implement insecure dummy authentication and present it as production security.

---

22. EXECUTION STATUS MODEL

Implement the following statuses:

CREATED
VALIDATING
QUEUED
RUNNING
RETRYING
RECONCILING
PUBLISHING
COMPLETED
FAILED
CANCEL_REQUESTED
CANCELLED

Implement valid state transitions.

Prevent invalid status changes.

Persist status changes.

Provide execution history and timestamps.

Implement cancellation propagation through readers, processors and writers.

---

23. OBSERVABILITY

Integrate Spring Boot Actuator, Micrometer and OpenTelemetry.

Create metrics for:

- Reports submitted.
- Reports completed.
- Reports failed.
- Active executions.
- Queue wait time.
- Execution duration.
- Rows read.
- Rows written.
- Rows rejected.
- Oracle read latency.
- Join processing duration.
- Mapping failures.
- Target write latency.
- Retry count.
- Memory utilization.
- Temporary disk usage.

Every log should include:

executionId
reportId
configVersion
stageId
sourceId
correlationId

Use structured logging.

Do not log credentials, sensitive customer data or unrestricted SQL parameter values.

---

24. SECURITY

Design for enterprise security.

Requirements:

- No credentials in YAML.
- Use OpenShift Secrets or approved enterprise secret management.
- Support secret references.
- Database accounts with least privilege.
- Read-only source access where possible.
- SQL injection prevention.
- Configuration validation.
- Path traversal prevention.
- Safe file handling.
- Output access control.
- API authentication and authorization integration.
- Sensitive data masking in logs.
- Encryption requirements for stored outputs.
- Secure temporary-file cleanup.

Do not invent the organization's authentication provider or secret-management implementation.

Use interfaces/configuration points where integration details are not available.

---

25. OPENSHIFT DEPLOYMENT

Create deployment-ready artifacts.

Use the same application image with separate API and worker roles where appropriate.

Generate:

- Dockerfile.
- OpenShift Deployment manifests.
- API Service.
- Route template where required.
- ConfigMaps.
- Secret reference examples.
- ServiceAccount.
- Resource requests and limits.
- Liveness probe.
- Readiness probe.
- Startup probe.
- Graceful shutdown configuration.
- Persistent storage configuration where necessary.
- NetworkPolicy example.
- HPA example.

Ensure:

- Non-root execution.
- Arbitrary OpenShift UID compatibility.
- Correct file permissions.
- Writable temporary directories.
- SIGTERM handling.
- Bounded graceful shutdown.
- Worker lease recovery.
- No dependency on pod-local persistent state.
- Appropriate resource limits.

Use environment-specific manifests or Kustomize overlays.

Do not hardcode production hostnames, credentials or internal endpoints.

---

26. TESTING REQUIREMENTS

Create comprehensive automated tests.

Unit tests

Test:

- YAML parsing.
- Configuration validation.
- SQL compilation.
- Filter construction.
- Mapping.
- Transformations.
- Join semantics.
- Duplicate keys.
- Null handling.
- Target validation.
- Failure classification.
- Execution state transitions.

Integration tests

Test:

- Oracle reader against an approved Oracle test environment or compatible integration setup.
- CSV reader.
- JSON reader.
- Excel reader.
- Join engine.
- All target writers.
- Spring Batch job.
- Metadata persistence.
- Checkpoint recovery.

Use Testcontainers where the required database images and licenses are available.

Do not pretend that a different database is an exact substitute for Oracle-specific behavior.

Failure tests

Simulate:

- Oracle disconnect.
- Query timeout.
- Missing CSV.
- Corrupted input.
- Invalid mapping.
- Disk full.
- Writer failure.
- Worker termination.
- Duplicate job submission.
- Duplicate worker claims.
- Restart from checkpoint.
- Configuration changes during execution.

Performance tests

Create test datasets for:

- 1 million records.
- 5 million records.
- 10 million records.

Test:

- Single report.
- Two concurrent reports.
- Four concurrent reports.
- Large enrichment.
- CSV output.
- JSON output.
- Excel output.

Measure:

- Throughput.
- Peak memory.
- CPU utilization.
- Oracle connection consumption.
- Disk usage.
- Execution duration.
- Restart duration.

Do not claim performance figures without actual benchmark results.

---

27. DOCUMENTATION DELIVERABLES

Create the following documentation under docs/.

1. architecture.md
2. component-design.md
3. execution-flow.md
4. configuration-reference.md
5. yaml-examples.md
6. source-reader-design.md
7. query-engine-design.md
8. join-engine-design.md
9. mapping-engine-design.md
10. target-writer-design.md
11. failure-recovery.md
12. checkpoint-recovery.md
13. scalability.md
14. security.md
15. database-schema.md
16. deployment-openshift.md
17. monitoring.md
18. testing-strategy.md
19. performance-tuning.md
20. developer-guide.md

Include Mermaid diagrams for:

- Overall architecture.
- Component interactions.
- Report execution sequence.
- Configuration compilation.
- DAG execution.
- Failure recovery.
- Checkpoint recovery.
- OCP deployment.
- Multiple worker execution.

Keep the documentation synchronized with the actual implementation.

---

28. IMPLEMENTATION APPROACH – MANDATORY PHASES

DO NOT generate the entire codebase in one step.

Work in phases.

Each phase must produce compilable, testable code.

PHASE 0 – REPOSITORY AND ENVIRONMENT ANALYSIS

First inspect:

- Existing repository.
- Existing coding conventions.
- Existing Maven structure.
- Available JDK.
- Existing Spring Boot dependencies.
- Existing enterprise libraries.
- Existing security standards.
- Existing deployment conventions.
- Existing configuration mechanisms.
- Existing CI/CD conventions.

Do not overwrite existing project conventions without justification.

Identify missing information.

Produce:

- Repository analysis.
- Proposed architecture.
- Dependency compatibility matrix.
- Package structure.
- Component responsibilities.
- Data flow.
- Important design decisions.
- Risks and assumptions.

Do not implement code yet.

Wait for approval of the architecture.

PHASE 1 – PROJECT FOUNDATION

Implement:

- Maven project.
- Java 25 configuration.
- Spring Boot application.
- Dependency management.
- Package structure.
- Common exceptions.
- Logging.
- Actuator.
- Configuration properties.
- Unit-test foundation.

Ensure:

mvn clean verify

passes.

PHASE 2 – CONFIGURATION FRAMEWORK

Implement:

- YAML parser.
- Report configuration records.
- YAML schema.
- Config validator.
- Config repository interface.
- Config compiler.
- Execution plan.
- Dependency resolver.
- DAG cycle detection.

Provide example YAML.

Create comprehensive tests.

PHASE 3 – CORE DATA MODEL

Implement:

- DataRecord.
- Dataset.
- DatasetSchema.
- RecordCursor.
- ExecutionContext.
- ExecutionPlan.
- ExecutionStage.
- CancellationToken.
- Resource management.

Make the design streaming and resource-safe.

PHASE 4 – ORACLE AND SQL ENGINE

Implement:

- DataSourceRegistry.
- HikariCP configuration.
- OracleSourceReader.
- JDBC Dataset.
- jOOQ QueryCompiler.
- FilterCompiler.
- ParameterBinder.
- SQL validation.

Add integration tests against an appropriate Oracle test environment.

PHASE 5 – FILE SOURCE READERS

Implement:

- CSV reader.
- JSON streaming reader.
- Excel streaming reader.

Add schema conversion and malformed-record handling.

PHASE 6 – JOIN ENGINE

Implement:

- JoinProcessor.
- HashJoinProcessor.
- DatabaseJoinProcessor.
- SortMergeJoinProcessor.
- JoinPlanner.
- Duplicate-key policies.
- Memory budget enforcement.

Test all join types.

Do not implement a memory-intensive strategy merely to satisfy an interface.

PHASE 7 – MAPPING ENGINE

Implement:

- TargetSchema.
- MappingEngine.
- TransformationRegistry.
- Initial transformations.
- Target validation.
- Data type conversions.

Add comprehensive tests.

PHASE 8 – TARGET WRITERS

Implement:

- CSV writer.
- JSON writer.
- Excel writer.
- Multiple worksheet support.
- Streaming output.
- Temporary output.
- OutputPublisher.

Test output correctness and large datasets.

PHASE 9 – SPRING BATCH INTEGRATION

Implement:

- Generic report job.
- Job launcher.
- Reader adapter.
- Processor adapter.
- Writer adapter.
- Job listeners.
- Persistent JobRepository.
- Execution metadata.
- Chunk configuration.

Test report execution end to end.

PHASE 10 – FAILURE RECOVERY

Implement:

- Checkpoint manager.
- Restart strategy.
- Retry classifier.
- Record quarantine.
- Failure handling.
- Cancellation.
- Idempotency.
- Output recovery.

Test pod termination and restart scenarios.

PHASE 11 – MULTI-REPORT EXECUTION

Implement:

- Persistent dispatch.
- Worker execution.
- Concurrency limits.
- Connection limits.
- Worker leases.
- Stale worker recovery.
- Bounded parallelism.

PHASE 12 – REST API AND OBSERVABILITY

Implement:

- Execution APIs.
- Status APIs.
- Cancellation.
- Output references.
- Metrics.
- Tracing.
- Audit.

PHASE 13 – OPENSHIFT

Implement:

- Dockerfile.
- API deployment.
- Worker deployment.
- Services.
- Configuration.
- Secret references.
- Probes.
- Resource limits.
- Storage.
- Graceful shutdown.
- Autoscaling examples.

PHASE 14 – PRODUCTION REVIEW

Conduct a complete review.

Check:

- Architecture consistency.
- Thread safety.
- Connection leaks.
- Memory leaks.
- Resource leaks.
- SQL injection.
- File handling.
- Configuration validation.
- Checkpoint correctness.
- Restart correctness.
- Output idempotency.
- Concurrent execution.
- Logging and monitoring.
- Security.
- Performance.

Produce a production-readiness report listing:

- Completed items.
- Outstanding items.
- Known limitations.
- Risks.
- Required organization-specific integrations.
- Benchmark results.
- Recommended next actions.

---

29. CODING STANDARDS

Follow these strictly.

1. Use Java 25 language features appropriately.
2. Prefer records for immutable DTOs and configuration models.
3. Use sealed interfaces where they improve domain modelling.
4. Use pattern matching where it improves clarity.
5. Use constructor injection.
6. Avoid field injection.
7. Keep Spring components stateless where possible.
8. Do not store report-specific mutable state in singleton beans.
9. Use try-with-resources.
10. Avoid unnecessary synchronization.
11. Avoid static mutable state.
12. Use BigDecimal for monetary and financial decimal values.
13. Use explicit date/time types.
14. Define time-zone semantics.
15. Use meaningful exception types.
16. Avoid catching Exception without a clear recovery policy.
17. Avoid silent exception suppression.
18. Avoid excessive abstraction.
19. Do not introduce unnecessary design patterns.
20. Keep interfaces focused.
21. Document non-obvious design decisions.
22. Do not generate placeholder implementations and mark them complete.
23. Do not create fake tests.
24. Do not hardcode credentials.
25. Do not hardcode report-specific business rules in the core engine.

Every implementation must include appropriate tests.

---

30. COPILOT WORKING INSTRUCTIONS

These instructions are extremely important.

Before coding

1. Inspect the complete existing repository.
2. Read all relevant existing documentation.
3. Identify existing reusable components.
4. Identify organizational standards.
5. Review dependency compatibility.
6. Create an implementation plan.
7. Identify architectural risks.
8. Present your proposed design.

Do not start generating hundreds of files immediately.

During implementation

For each phase:

1. Explain the intended design.
2. List the files to be created or modified.
3. Implement the code.
4. Run compilation.
5. Run unit tests.
6. Run applicable integration tests.
7. Fix errors.
8. Review resource management.
9. Review thread safety.
10. Update documentation.
11. Summarize completed work.
12. List remaining tasks.

Do not silently skip failed tests.

Do not claim something works without executing the relevant tests.

Design review discipline

Whenever you identify a design issue:

- Explain the issue.
- Explain the impact.
- Suggest alternatives.
- Recommend one solution.
- Update the architecture documentation.

Do not change fundamental architectural decisions silently.

Dependency discipline

Before adding a dependency:

- Check if it already exists.
- Check if an existing enterprise-approved library provides the functionality.
- Verify compatibility with Java 25 and the selected Spring Boot version.
- Check licensing and organization policy.
- Document why it is needed.

Documentation discipline

Every significant class should have clear responsibility and useful JavaDoc where appropriate.

Every interface should document:

- Its responsibility.
- Lifecycle.
- Resource ownership.
- Thread-safety expectations.
- Failure behavior.

---

31. ACCEPTANCE CRITERIA

The project will be considered ready for an initial production-readiness review only when:

1. A report can be defined using YAML.
2. The YAML is validated before execution.
3. Oracle records can be streamed.
4. CSV enrichment can be performed.
5. Database joins can be configured.
6. Mapping is configurable.
7. Target schemas are configurable.
8. CSV output works.
9. Excel output works with multiple worksheets.
10. JSON output works using streaming.
11. Multiple reports can run concurrently.
12. Memory consumption is bounded.
13. Source and target failures are handled.
14. Invalid records can be quarantined.
15. Report execution can recover from a worker restart.
16. Checkpoints correspond to committed work.
17. Output publication prevents incomplete artifacts being presented as complete.
18. Execution status is persisted.
19. Monitoring metrics are available.
20. OCP manifests are provided.
21. Automated tests pass.
22. Performance benchmarks are documented.
23. Security review is completed.
24. Known limitations are documented.

---

32. FIRST ACTION – DO NOT IMPLEMENT YET

Start with PHASE 0 only.

Inspect the repository and available environment.

Then prepare these deliverables:

A. Architecture overview.

B. Component and package structure.

C. Interface design.

D. Core domain model.

E. Configuration YAML specification.

F. Execution sequence diagram.

G. Failure and recovery design.

H. Scalability and concurrency design.

I. Maven dependency proposal with compatibility verification.

J. OpenShift deployment architecture.

K. Implementation roadmap with file-level breakdown.

L. Risks, assumptions and unanswered organization-specific questions.

Present the design for review.

Wait for my approval before starting PHASE 1.

Do not make assumptions about organization-specific Oracle credentials, authentication, storage, Git repository, CI/CD, OpenShift policies or network access.

Where information is unavailable, introduce clean integration interfaces and clearly document the required configuration.

The final goal is a reusable enterprise reporting platform, not a one-off report application.

Quality, correctness, maintainability, security, restartability and performance are more important than the amount of code generated.