> **Note on diagrams:** This Markdown version is a text rendering of the Solution Architecture Document.
> Architecture diagrams (Figures 6–10) are embedded in the source `.docx` and referenced below as placeholders.
> The authoritative document with full diagrams is `solution_architecture.docx`.

---

# SOLUTION ARCHITECTURE DOCUMENT

## Shell Script to Java Migration

*XML Processing Pipeline — Head End System to MDM*

**Version 0.1 — DRAFT**

## Project Details

| **Field** | **Detail** |
| --- | --- |
| Project Name | Shell Script to Java XML Processing Migration |
| Project Sponsor | TBD |
| Solution Architect | TBD |
| Business Owner | TBD |
| Date Created | 2025-07-01 |
| Document Status | Draft |
| Version | 0.1 |


## Document Control — Version History

| **Version** | **Date** | **Author** | **Status** |
| --- | --- | --- | --- |
| 0.1 | 2025-07-01 | Solution Architect | Draft |


## Contents

---

## 1. Introduction
### 1.1 Purpose of Document
This Solution Architecture Document (SAD) defines the proposed
architecture for migrating the existing shell script-based XML
processing pipeline to a Java application. The document captures the
current state, identifies the technical deficiencies driving the
migration, and specifies the target-state design that will address those
deficiencies.

This document is intended to guide the development team during
implementation, provide a basis for design review, and serve as a
reference artefact for ongoing support and governance.

### 1.2 Audience

| **Audience** | **Purpose** |
| --- | --- |
| Solution Architect | Owns and maintains this document |
| Development Team | Implements the Java application as specified |
| Technical Lead / Engineering Manager | Reviews and approves the design |
| Operations / Infrastructure | Plans deployment, environment, and monitoring |
| Project Sponsor / Business Owner | Reviews executive summary and solution options |


### 1.3 Usage
This document should be read in conjunction with the project charter,
technical requirements specification, and any applicable enterprise
architecture standards. Sections 2 and 3 are mandatory reading for all
stakeholders. Sections 4 through 11 are targeted at technical audiences.
Appendix A provides traceability back to requirements.

## 2. Project Information
### 2.1 Business Context
The organisation relies on a daily automated process to receive,
prepare, and load metering data from the Head End System (HES) into the
Meter Data Management (MDM) system. This process underpins critical
business operations including billing, network monitoring, and
regulatory reporting. Any delay or failure in this pipeline directly
affects the organisation\'s ability to fulfil its obligations to
customers and regulators.

In recent periods, this daily process has been placing the underlying
server infrastructure under significant strain during the processing
window. The server becomes heavily loaded to the point where it impacts
operational stability, and there is a growing risk that as metering data
volumes increase, the current process will no longer be able to complete
within the required daily timeframe.

The root cause of this strain has been identified, and a straightforward
solution is available. By replacing the current processing approach with
a more efficient Java-based application, the organisation can eliminate
the performance bottleneck entirely — allowing the same daily workload
to be completed faster, with far less impact on infrastructure, and with
greater resilience as volumes grow in the future.

Beyond the immediate performance benefit, the new solution will also
improve the organisation\'s ability to support and maintain the pipeline
over time. The current implementation is difficult to test, change, and
troubleshoot. The replacement will be built to modern software
engineering standards — making it easier for the team to manage,
extend, and support without specialist knowledge of the existing
scripts.

### 2.2 Scope
**In Scope**

-   Decompression of .tar.gz archives containing XML files received from
    the Head End System

-   XSLT transformation of XML files using the Saxon9pe library

-   Managed file transfer of transformed XML files to the MDM system

-   Java application development to replace all shell scripts performing
    the above functions

-   Single JVM execution model — Saxon9pe loaded once per run,
    eliminating per-file JVM startup overhead

-   Multi-threaded concurrent file processing using a configurable Java
    ExecutorService thread pool

-   Non-functional requirements: performance, reliability, scalability,
    and operability

**Out of Scope**

-   Changes to the Head End System or its data formats, schemas, or
    delivery schedule

-   Changes to the FTP server configuration, folder structure, or access
    controls

-   Changes to the MDM system, its inbound interface, or downstream
    processing logic

-   Changes to the XSLT stylesheets themselves — stylesheet content
    and logic are assumed correct and stable

-   Network infrastructure modifications, firewall rule changes, or
    changes to routing between systems

-   Monitoring and alerting tooling — assumed to be provided by the
    existing platform operations team

-   User interface development of any kind — the solution is a
    headless batch application

-   Real-time or event-driven processing — the solution retains the
    existing scheduled batch execution model

-   Data warehouse integration or reporting beyond the daily processing
    summary report

-   Cloud migration or containerisation of the solution — deployment
    remains on the existing application server

-   Disaster recovery infrastructure provisioning — DR runbook will be
    produced but no new DR infrastructure is in scope

-   Licence procurement — Saxon9pe licence verification is an action
    item but procurement (if required) is managed separately

### 2.3 Analysis
A root-cause analysis of the CPU utilisation issue identified the
following contributing factors:


| **Finding** | **Impact** |
| --- | --- |
| JVM instantiated once per XML | 3,000 JVM startups per day; each incurs |
| file via shell exec | \~200--500ms of overhead, consuming |
| significant CPU time before any |  |
| transformation work begins |  |
| Shell scripts have no native | Files compete unpredictably for CPU and |
| multi-threading capability; | I/O resources; peak resource spikes |
| parallelism is achieved only | cannot be controlled or tuned; a |
| through unmanaged process | runaway process can destabilise the |
| forking with no control over | entire server; there is no mechanism to |
| concurrency limits, resource | throttle processing when the server is |
| consumption, or failure | under load |
| isolation |  |
| 30 GB of data processed with no Processing window is unnecessarily |  |
| concurrency management | long; throughput cannot be improved |
| without architectural change |  |
| No connection pooling for MDM | Each file transfer opens a new |
| transfer | connection, adding latency and |
| connection overhead across 3,000 |  |
| transfers |  |
| Shell scripts difficult to test High operational risk; changes require |  |
| and maintain | manual regression testing; failures are |
| hard to diagnose from logs alone |  |


**Figure 6 — Baseline Architecture (As-Is): ArchiMate 3 Technology
Viewpoint**

![Baseline Architecture As-Is ArchiMate 3 Technology
Viewpoint](media/b93ca84693e975c8d102f9ce95732bc23ccd5556.png "Baseline Architecture As-Is ArchiMate 3 Technology Viewpoint"){width="6.5in"
height="2.9791666666666665in"}

Figure 6 presents the as-is architecture using ArchiMate 3 notation
across three layers. The Business Layer (yellow) shows the Metering Data
Ingestion Process realising the Daily Batch Data Load Service — the
business capability that must be preserved. The Application Layer (blue)
shows the Shell Script Orchestrator invoking Saxon9pe.jar via
command-line execution for each XML file, spawning a new JVM per
invocation (highlighted in red as the pain point). The Technology Layer
(green) illustrates the consequence: 3,000 discrete JVM instances per
daily run, each loading its own copy of the Saxon9pe artifact, causing
the CPU saturation identified in the analysis.

## 3. Solution Description
### 3.1 Solution Elements
The proposed solution is a standalone Java application that internalises
all three pipeline stages — decompression, XSLT transformation, and
MDM transfer — within a single JVM process. The solution addresses two
distinct root causes identified in the analysis: the absence of a
persistent JVM and the absence of controlled concurrency. The key design
elements are:

-   Single JVM lifecycle: Saxon9pe is loaded once as a library
    dependency; the Processor and XsltTransformer objects are
    initialised once at startup and reused across all 3,000 files,
    eliminating per-file JVM startup overhead

-   Controlled multi-threading: A configurable ExecutorService thread
    pool processes files concurrently with a defined concurrency limit,
    replacing the unmanaged process forking of the shell scripts; thread
    pool size is a tunable configuration parameter

-   Streaming decompression: TarArchiveInputStream (Apache Commons
    Compress) reads .tar.gz entries without fully materialising the
    archive on disk

-   Managed file transfer: An FTP client (Apache Commons Net)
    establishes a single FTP session to the MDM system and uses the mput
    command to bulk-transfer all transformed XML files in one
    connection, replacing the per-file connection overhead of the
    current shell scripts

-   Observability: Structured logging (SLF4J + Logback) and a summary
    report on completion

**Figure 8 — Solution Elements: JVM Lifecycle & Concurrent File
Processing**

![Solution Elements JVM Lifecycle and Concurrent File
Processing](media/diag_jvm_concurrency.png "Solution Elements JVM Lifecycle and Concurrent File Processing"){width="6.5in"
height="4.020177165354331in"}

Figure 8 illustrates how the seven solution elements interact within the
single JVM boundary, and how the JVM lifecycle and thread pool together
reduce total file transformation time. The diagram reads across four
zones: (1) JVM Startup & Initialisation — the Saxon Processor,
XsltExecutable, thread pool and supporting components are all
initialised once at JVM startup, eliminating the 3,000-times-per-day
cost paid by the current shell scripts; (2) Ingest — the FTP Client
retrieves archives and the Decompressor streams XML files into the
thread pool queue; (3) Concurrent Execution Engine — eight threads
simultaneously process files through Decompress → Transform → Transfer,
all sharing the single thread-safe Saxon Processor instance; each thread
creates only a lightweight XsltTransformer per file; (4) Processing Time
Comparison — the bottom bar chart shows the combined effect:
approximately 34% of as-is time is pure JVM startup overhead (eliminated
in the to-be), and 8-thread parallelism reduces the remaining processing
to roughly 70% less total wall-clock time (illustrative).

### 3.2 Business Process
The logical processing flow after migration is as follows:


| **Step** | **Description** |
| --- | --- |
| 1\. Trigger | Scheduled job (cron or enterprise scheduler) launches the Java |
| application |  |
| 2\. FTP Poll Application connects to the FTP server and retrieves new .tar.gz |  |
| files |  |
| 3\. | Each .tar.gz is decompressed in-memory or to a staging directory; |
| Decompress | individual XML files are extracted |
| 4\. XSLT | XML files are transformed using the embedded Saxon9pe Processor |
| Transform | (single JVM, thread-safe transformer) |
| 5\. MDM | Transformed XML files are transferred to the MDM system via an |
| Transfer | FTP session using the mput command, which bulk-transfers all |
| transformed files in a single connection |  |
| 6\. Cleanup | Source archives are archived or deleted per retention policy; |
| processing report is written |  |


### 3.3 Hardware

| **Component** | **Current** | **Proposed** |
| --- | --- | --- |
| Application Server | Existing Unix host | Same host (no new |
| running shell scripts | hardware required); JVM |  |
| heap and thread pool to |  |  |
| be tuned during |  |  |
| performance testing |  |  |
| CPU Utilisation | High and unpredictable | Controlled and tunable |
| — unmanaged shell | — a fixed-size thread |  |
| process forking causes | pool bounds the degree of |  |
| uncontrolled resource | parallelism; CPU usage |  |
| spikes during the | becomes predictable and |  |
| processing window | configurable |  |
| Memory | Low per-process (shell | Moderate and bounded --- |
| processes are | JVM heap holds Saxon |  |
| lightweight) but | processor and thread pool |  |
| uncontrolled number of | buffers; memory |  |
| concurrent processes | consumption is |  |
| predictable within |  |  |
| configured bounds |  |  |
| Storage | Temporary disk for | Same; streaming |
| extracted XML files | decompression reduces |  |
| peak disk usage; staging |  |  |
| disk requirement bounded |  |  |
| by thread pool size × |  |  |
| file size |  |  |


### 3.4 Solution Dependencies

| **Dependency** | **Type** | **Notes** |
| --- | --- | --- |
| Saxon9pe.jar | Library | Must be on application classpath; |
| licence must be validated for embedded |  |  |
| use |  |  |
| Apache Commons | Library | Provides TarArchiveInputStream for |
| Compress | .tar.gz decompression |  |
| Apache Commons Net | Library | FTP client for inbound file retrieval |
| / JSch | and MDM transfer via mput |  |
| SLF4J + Logback | Library | Structured logging framework |
| Java 11+ | Runtime | Minimum JDK version; confirm with |
| infrastructure team |  |  |
| FTP Server | External | Provides inbound .tar.gz archives from |
| System | Head End System |  |
| Head End System | External | Source of metering data; no interface |
| (HES) | System | changes required |
| MDM System | External | Target for transformed XML files; files |
| System | transferred via FTP mput command in a |  |
| single session |  |  |


## 4. Architectural Governance
The architectural governance describes the architectural goals,
assumptions, constraints, risks, decisions and issues that are
applicable regardless of the solution option chosen.

### 4.1 Architectural Goals
Goals are the principles the solution design is aiming to support.


| **ID** | **Goal** |
| --- | --- |
| G1 | **Performance ---** The solution must process 3,000 XML files |
| of 10 MB each within the agreed daily processing window, |  |
| minimising CPU utilisation by eliminating repeated JVM |  |
| instantiation. |  |
| G2 | **Scalability ---** The solution must be configurable to |
| handle increasing file volumes (up to 5,000 files per day) |  |
| without requiring architectural change; scaling must be |  |
| achievable through configuration of the thread pool and JVM |  |
| heap. |  |
| G3 | **Controlled Concurrency ---** The solution must replace |
| unmanaged shell process forking with a controlled |  |
| multi-threading model. The degree of parallelism must be |  |
| tunable via configuration, enabling the operations team to |  |
| balance throughput against server resource consumption without |  |
| code changes. |  |
| G4 | **Robustness ---** The solution must tolerate individual |
| file-level failures without aborting the entire processing |  |
| run. Failed files must be quarantined, logged, and reported |  |
| without impacting the processing of remaining files. |  |
| G4 | **Loose Coupling ---** The Java application must not introduce |
| tight coupling to the Head End System, FTP server, or MDM |  |
| system interfaces. Changes to transfer protocols or file |  |
| formats must be isolatable to a single configuration or |  |
| adapter layer. |  |
| G5 | **Manageability ---** The solution must emit structured |
| operational logs and a daily processing summary report. All |  |
| configuration (thread pool size, file paths, credentials, XSLT |  |
| stylesheet location) must be externalised and changeable |  |
| without code modification. |  |
| G6 | **Reusability ---** Core processing components (decompressor, |
| transformer, transfer client) must be designed as discrete, |  |
| independently testable modules so they may be reused or |  |
| replaced independently in future pipeline enhancements. |  |


### 4.2 Architectural Assumptions
Assumptions describe the conditions and capabilities that will be
assumed true of the systems and infrastructure involved in the solution
design.


| **ID** | **Assumption** |
| --- | --- |
| A1 | The Saxon9pe licence permits use of the library as an embedded |
| dependency within a Java application. This will be confirmed |  |
| with the vendor prior to development commencing. |  |
| A2 | Java 11 or higher is available, or can be installed, on the |
| existing application server without requiring new hardware |  |
| procurement or operating system upgrade. |  |
| A3 | The existing XSLT stylesheets are fully compatible with the |
| Saxon9pe Java API (net.sf.saxon.s9api) and do not rely on |  |
| command-line-specific behaviours of the Saxon CLI invocation. |  |
| A4 | The FTP server supports SFTP or FTPS for secure inbound file |
| retrieval, or alternatively that the network segment between |  |
| the application server and FTP server is adequately secured by |  |
| network controls. The MDM system accepts file delivery via FTP |  |
| mput from the application server. |  |
| A5 | The MDM system accepts inbound file delivery via FTP and |
| supports the mput command for bulk file transfer in a single |  |
| session. FTP host, credentials, and target directory path are |  |
| available to the development team for integration testing. |  |
| A6 | Daily file volumes will not exceed 5,000 files within the |
| 12-month period following production deployment, allowing the |  |
| thread pool and heap sizing determined during performance |  |
| testing to remain valid. |  |
| A7 | The application server has sufficient disk capacity to hold |
| the staging and quarantine directories concurrently during a |  |
| full daily processing run (\~30 GB headroom required). |  |


### 4.3 Architectural Constraints
Constraints impose restrictions under which the solution must operate.
The solution design must cater for these constraints.


| **ID** | **Constraint** |
| --- | --- |
| C1 | The solution must be deployable on the existing application |
| server without procurement of new hardware. JVM heap and |  |
| thread pool parameters must be tuned within the existing |  |
| server\'s CPU and memory envelope. |  |
| C2 | The Saxon9pe jar version must remain consistent with the XSLT |
| stylesheets currently in production use. Upgrading the Saxon |  |
| version requires re-validation of all stylesheets and is out |  |
| of scope for this project. |  |
| C3 | The daily processing window must not exceed the SLA agreed |
| with the business. The solution must complete processing of |  |
| all 3,000 files within this window under normal operating |  |
| conditions. |  |
| C4 | No changes may be made to the Head End System, the FTP server |
| configuration, or the MDM system interfaces. The Java |  |
| application must conform to the existing protocols and file |  |
| formats. |  |
| C5 | The solution must adhere to the organisation\'s Java coding |
| standards, security baseline, and approved open-source |  |
| software register. All third-party libraries must be assessed |  |
| for licence compatibility before use. |  |
| C6 | Application credentials (FTP, MDM) must not be stored in plain |
| text in configuration files or source code. Credential storage |  |
| must comply with the organisation\'s secrets management |  |
| policy. |  |


### 4.4 Architectural Risks
Risks are statements about unknown events, states, capabilities, and
circumstances that may or may not come to pass.


| **ID** | **Risk** |
| --- | --- |
| R1 | Saxon9pe licence terms may not permit embedding within a Java |
| application as a library dependency. If confirmed, the project |  |
| must evaluate Saxon-HE (open-source) as an alternative, which |  |
| may require stylesheet compatibility testing and could impact |  |
| the project timeline. |  |
| R2 | Concurrent XSLT transformation of large XML files (10 MB each) |
| may cause JVM heap exhaustion under the configured thread pool |  |
| size. If not identified and tuned during performance testing, |  |
| this could result in OutOfMemoryError failures in production. |  |
| R3 | The MDM system\'s FTP mput interface may impose a limit on the |
| number of files transferable in a single mput session. If the |  |
| daily file count exceeds this limit, the application must |  |
| split the transfer into batched mput calls. This risk should |  |
| be confirmed with the MDM team before development of the |  |
| transfer component commences. |  |
| R4 | XSLT stylesheets that rely on implicit behaviours of the Saxon |
| CLI (e.g. default parameter handling, message output routing) |  |
| may produce different output when invoked via the Java API. |  |
| Undetected transformation differences could result in data |  |
| quality issues in the MDM system. |  |
| R5 | If the parallel run phase reveals discrepancies in output |
| files between the old and new implementations, the |  |
| investigation and resolution effort could extend the migration |  |
| timeline and delay the production cutover. |  |


### 4.5 Security Risk Ratings
Security risks are assessed using the corporate risk framework.
Likelihood and consequence ratings are: Low, Medium, High.


| **ID** | **Justification for Likelihood | **Likelihood** | **Consequence** | **Risk** |
| --- | --- | --- | --- | --- |
| and Consequence** |  |  |  |  |
| RS1 | Credential Exposure — FTP and Medium | High | **High** |  |
| MDM credentials stored |  |  |  |  |
| insecurely (plain text config, |  |  |  |  |
| logs, or source control) could |  |  |  |  |
| be accessed by an unauthorised |  |  |  |  |
| party. Likelihood is Medium as |  |  |  |  |
| misconfiguration is common |  |  |  |  |
| during initial deployment. |  |  |  |  |
| Consequence is High as |  |  |  |  |
| credentials provide access to |  |  |  |  |
| metering infrastructure. |  |  |  |  |
| RS2 | Malformed XML Injection — A | Low | Medium | **Medium** |
| malicious or malformed XML file |  |  |  |  |
| in the inbound archive could |  |  |  |  |
| exploit XML parser |  |  |  |  |
| vulnerabilities (e.g. XXE — |  |  |  |  |
| XML External Entity injection) |  |  |  |  |
| within the Saxon processing |  |  |  |  |
| context. Likelihood is Low |  |  |  |  |
| given the controlled HES |  |  |  |  |
| source, but consequence is |  |  |  |  |
| Medium as it could cause |  |  |  |  |
| application errors or |  |  |  |  |
| unintended file system access. |  |  |  |  |
| RS3 | Insecure File Transfer — The | Low | Medium | **Medium** |
| MDM transfer uses FTP |  |  |  |  |
| (plaintext protocol) via mput. |  |  |  |  |
| If the network segment between |  |  |  |  |
| the application server and MDM |  |  |  |  |
| system is not adequately |  |  |  |  |
| secured, metering XML data |  |  |  |  |
| could be intercepted in |  |  |  |  |
| transit. Likelihood is Low on |  |  |  |  |
| an internal network segment, |  |  |  |  |
| but consequence is Medium given |  |  |  |  |
| the sensitivity of metering |  |  |  |  |
| data and applicable privacy |  |  |  |  |
| obligations. Network-level |  |  |  |  |
| encryption (VPN or private |  |  |  |  |
| VLAN) should be confirmed with |  |  |  |  |
| the network team as a |  |  |  |  |
| compensating control. |  |  |  |  |


### 4.6 Architectural Decisions
Decisions are major strategic choices relating to the division of roles,
technology stacks, patterns, and approaches adopted. They provide a
record of intent for the solution design.


| **ID** | **Decision** |
| --- | --- |
| D1 | Java is selected as the implementation language. Rationale: |
| Saxon9pe provides a native Java API (net.sf.saxon.s9api) |  |
| enabling direct in-process invocation of XSLT transformation |  |
| without subprocess overhead. The organisation has existing |  |
| Java expertise and infrastructure. |  |
| D2 | A single JVM process will be used for the entire daily |
| processing run. The Saxon Processor object will be initialised |  |
| once at application startup and shared across all |  |
| transformation threads. Rationale: This directly eliminates |  |
| the root cause of the CPU utilisation problem — 3,000 JVM |  |
| startup cycles per day. |  |
| D3 | A fixed-size thread pool |
| (java.util.concurrent.ExecutorService) will replace the |  |
| unmanaged process forking of the existing shell scripts as the |  |
| concurrency mechanism. Each thread processes one XML file at a |  |
| time through the full pipeline (decompress → transform → |  |
| transfer). Pool size will be externalised as a configuration |  |
| parameter and tuned during performance testing. Rationale: |  |
| Controlled concurrency replaces unpredictable resource spikes |  |
| with a bounded, tunable parallelism model; Java threads share |  |
| the single JVM heap and Saxon Processor instance, avoiding the |  |
| overhead of process creation. |  |
| D4 | Apache Commons Compress will be used for .tar.gz |
| decompression. Rationale: Mature, well-maintained library with |  |
| streaming support, avoiding full materialisation of archives |  |
| on disk. |  |
| D5 | All configuration (FTP host/credentials, MDM FTP |
| host/credentials/target-directory, mput batch size, XSLT |  |
| stylesheet path, thread pool size, directory paths) will be |  |
| externalised to an application.properties file and/or |  |
| environment variables. No configuration will be hardcoded. |  |
| Rationale: Supports environment promotion (Dev → Test → Prod) |  |
| without code changes. |  |
| D6 | The application will be packaged as an executable fat JAR (all |
| dependencies bundled). Rationale: Simplifies deployment — a |  |
| single artefact with no classpath management required on the |  |
| target server. |  |
| D7 | File-level exception handling will be implemented so that a |
| failure in transforming or transferring a single file does not |  |
| abort processing of remaining files. Failed files are moved to |  |
| a quarantine directory. Rationale: Supports the robustness |  |
| architectural goal (G3) and prevents a single bad file from |  |
| causing a total processing failure. |  |


### 4.7 Architectural Issues
Issues require further investigation and resolution, and may be related
to identified risks.


| **ID** | **Issue** |
| --- | --- |
| I1 | Saxon9pe Licence Compatibility (relates to R1): The Saxon9pe |
| licence terms must be reviewed with the vendor or legal team |  |
| to confirm whether embedding the JAR as a library dependency |  |
| within a commercial Java application is permitted. Resolution |  |
| required before development commences. |  |
| I2 | MDM Transfer Batch Limit (relates to R3): The MDM system |
| accepts files via FTP mput. It must be confirmed with the MDM |  |
| team whether a single mput session can transfer all 3,000 |  |
| files, or whether the application must implement batched mput |  |
| calls. Maximum files per mput session must be documented |  |
| before the transfer component is designed. |  |
| I3 | XSLT Stylesheet API Compatibility (relates to R4): A technical |
| spike is required to validate that all XSLT stylesheets |  |
| currently used in production produce identical output when |  |
| invoked via the Saxon9pe Java API compared to the current CLI |  |
| invocation. This must be completed and signed off before the |  |
| parallel run phase. |  |
| I4 | Application Server Java Version: The Java version currently |
| installed on the application server has not been confirmed. If |  |
| Java 11 is not available, an infrastructure request must be |  |
| raised to install an approved JDK. This has a dependency on |  |
| the organisation\'s software approval process and could impact |  |
| the project timeline. |  |
| I5 | Secrets Management Approach: The approved mechanism for |
| storing FTP and MDM credentials on the application server has |  |
| not been confirmed (e.g. encrypted properties file, |  |
| environment variables injected by scheduler, HashiCorp Vault). |  |
| This must be agreed with the security and infrastructure teams |  |
| before the deployment design is finalised. |  |


## 5. Solution Options
### 5.1 Excluded Options
The following potential approaches were considered but excluded from
detailed analysis:

-   Python-based pipeline: Python offers similar capabilities but
    introduces a new runtime to maintain and lacks the native Saxon Java
    API integration available to Java.

-   Commercial ETL platform: Enterprise ETL tools (e.g. Informatica,
    MuleSoft) would introduce significant licensing cost and
    architectural complexity disproportionate to the problem scope.

-   Cloud-based processing: Migrating the pipeline to a cloud function
    or container service is architecturally feasible but is a broader
    infrastructure initiative beyond the scope of this project.

### 5.2 Considered Options
#### 5.2.1 Option 1 — Optimised Shell Scripts with JVM Reuse via Daemon
Run Saxon9pe inside a long-lived JVM daemon process (e.g. Nailgun) that
shell scripts communicate with via a socket. This avoids repeated JVM
startup without rewriting the pipeline.


| **Dimension** | **Assessment** |
| --- | --- |
| Complexity | Medium — requires Nailgun server setup and socket |
| communication |  |
| Risk | Medium — Nailgun is a third-party tool with limited |
| active maintenance |  |
| Maintainability | Low — shell scripts remain; operational complexity |
| increases |  |
| Performance Gain | Moderate — eliminates JVM startup but retains shell |
| script overhead |  |


#### 5.2.2 Option 2 — Java Application (Recommended)
Develop a standalone Java application that natively embeds Saxon9pe and
manages the full pipeline lifecycle within a single JVM process with a
controlled thread pool.


| **Dimension** | **Assessment** |
| --- | --- |
| Complexity | Medium — standard Java development; well-understood |
| patterns |  |
| Risk | Low — mature technology stack; Saxon Java API is |
| well documented |  |
| Maintainability | High — single codebase; unit testable; |
| version-controlled |  |
| Performance Gain | High — single JVM startup; parallel processing; no |
| inter-process overhead |  |


#### 5.2.3 Option 3 — Doing Nothing
Retain the current shell script implementation with no changes.


| **Dimension** | **Assessment** |
| --- | --- |
| Complexity | None |
| Risk | High — production CPU saturation continues; risk of |
| processing window overrun as volumes grow |  |
| Maintainability | Low — shell scripts are difficult to test and |
| extend |  |
| Performance Gain | None |


### 5.3 Recommended Option — Java Application (Option 2)
**Option Description**

A standalone Java application is developed to replace all shell scripts.
The application loads Saxon9pe as a library, initialises a single Saxon
Processor at startup, and uses a thread pool to concurrently transform
XML files. FTP inbound retrieval is handled by an FTP client (Apache
Commons Net). Outbound transfer to the MDM system is performed via a
single FTP session using the mput command to bulk-transfer all
transformed files. The application is packaged as an executable JAR and
invoked by the existing scheduler.

**High Level Solution Diagram & Table**

**Figure 7 — Target Architecture (To-Be): ArchiMate 3 Technology
Viewpoint**

![Target Architecture To-Be ArchiMate 3 Technology
Viewpoint](media/7252aece7a6b52381ae89d1b5591d8e2675d9a8f.png "Target Architecture To-Be ArchiMate 3 Technology Viewpoint"){width="6.5in"
height="3.125in"}

Figure 7 presents the to-be architecture using ArchiMate 3 notation. The
Business Layer (yellow) is unchanged — the same business process and
service are retained, demonstrating that the migration is purely a
technical improvement. The Application Layer (blue) shows the Java XML
Processor Application grouping all pipeline components (FTP Client,
Decompressor, ExecutorService Thread Pool, XsltTransformer, Transfer
Client, File State Tracker) within a single application boundary, with
Saxon9pe modelled as a single shared Application Component (green)
rather than a per-file invocation. The Technology Layer (green) shows a
single JVM System Software instance on the Application Server Node,
containing the thread pool, the fat JAR artifact, and configuration ---
contrasting directly with the 3,000 JVM instances in the as-is view. The
two green benefit callouts at the bottom of the diagram mark the two
root causes eliminated by the solution.


| **Component** | **Technology** | **Role** |
| --- | --- | --- |
| Java Application | Java 11+, | Orchestrates all pipeline |
| Maven/Gradle | stages |  |
| XSLT Engine | Saxon9pe (embedded) | Transforms XML files; single |
| instance, thread-safe |  |  |
| Thread Pool | Java ExecutorService | Manages concurrent file |
| processing |  |  |
| Decompression | Apache Commons | Reads .tar.gz streams |
| Compress |  |  |
| FTP Client | Apache Commons Net / | Inbound file retrieval; MDM |
| JSch | transfer |  |
| Logging | SLF4J + Logback | Structured operational |
| logging |  |  |
| Scheduler | Existing enterprise | Triggers daily execution |
| scheduler / cron |  |  |


**High Level Estimate**


| **Phase** | **Estimate | **Notes** |
| --- | --- | --- |
| (Days)** |  |  |
| Design & TDR | 3 | Architecture finalisation and |
| design review |  |  |
| Development | 10 | Core application, unit tests, |
| integration tests |  |  |
| Performance Testing | 3 | Benchmark against current |
| production volumes |  |  |
| UAT & Parallel Run | 5 | Run alongside existing |
| scripts; compare outputs |  |  |
| Production Deployment | 1 | Cutover with rollback plan |
| Total | \~22 | Subject to resource |
| availability |  |  |


**Pros and Cons**


| **Pros** | **Cons** |
| --- | --- |
| Single JVM eliminates 3,000 startup Initial development effort required |  |
| cycles per day |  |
| Thread pool provides controlled, | JVM heap sizing requires profiling |
| tunable parallelism | and tuning |
| Fully unit-testable Java code | Saxon9pe licence terms must be |
| verified for embedded use |  |
| Improved maintainability and | Requires Java runtime on the |
| version control | application server |
| Scales to higher future volumes |  |
| with configuration change |  |


**Assumptions**

-   Saxon9pe licence permits embedding within a Java application (to be
    confirmed with vendor)

-   The existing FTP server and MDM transfer protocol will remain
    unchanged

-   Java 11 or higher is available or can be installed on the
    application server

-   The existing XSLT stylesheets are compatible with the Saxon9pe Java
    API

-   Daily file volumes will not exceed 5,000 files within the next 12
    months

**Constraints**

-   The solution must be deployable on the existing application server
    without new hardware

-   The processing window must not exceed the current agreed SLA

-   The Saxon9pe jar version must remain consistent with the stylesheets
    currently in use

**Risks**


| **Risk** | **Likelihood** | **Impact** | **Mitigation** |
| --- | --- | --- | --- |
| Saxon9pe licence does Low | High | Verify licence before |  |
| not permit embedded | development commences; evaluate |  |  |
| use | Saxon-HE (open source) as |  |  |
| fallback |  |  |  |
| JVM memory pressure | Medium | Medium | Profile during performance |
| under concurrent load | testing; tune thread pool size |  |  |
| and heap settings |  |  |  |
| XSLT stylesheet | Low | High | Validate key stylesheets |
| incompatibility with | against Saxon Java API during |  |  |
| Java API | development spike |  |  |
| Parallel run reveals | Medium | Medium | Define output comparison test |
| output discrepancy | suite before UAT commences |  |  |


**Recommendation Reason**

Option 2 (Java Application) is recommended because it directly addresses
both root causes of the CPU utilisation problem identified in the
analysis. First, embedding Saxon9pe as a native library eliminates the
3,000 JVM startup cycles per day that are the primary driver of CPU
load. Second, replacing unmanaged shell process forking with a
controlled Java ExecutorService thread pool gives the operations team a
tunable, predictable concurrency model — enabling parallel throughput
while preventing runaway resource consumption. Together, these two
capabilities deliver a solution that is faster, more stable under load,
and able to scale to future volumes through configuration alone. The
technology stack is mature and well understood, and the estimated effort
is proportionate to the operational risk being addressed.

**Organisational Change Impact for Recommended Option**

-   Operations team will need to update runbooks and monitoring scripts
    to reflect the new executable JAR deployment model

-   On-call procedures should be updated to include JVM heap dump
    collection in the event of application failure

-   Development team will require onboarding to the Saxon Java API and
    the new codebase

**Other Tasks and Activities for Recommended Option**

-   Confirm Saxon9pe licence terms with vendor

-   Complete EARB submission and obtain approval

-   Establish Git repository and CI/CD pipeline for the new Java
    application

-   Define and execute performance benchmark test plan

-   Update operational runbooks and monitoring dashboards

## 6. Quality Architecture
The quality architecture describes how the non-functional aspects of the
solution will be addressed. Often the non-functional aspects have
service level agreements and objective measurements associated with
them. Non-functional requirements are captured as part of the solution
specification. The quality architecture restates what those requirements
are and how they will be addressed.

These quality attributes are aligned with ISO 9126, which describes
quality standards for software.


| **Measure** | **Requirement** | **Design Response** |
| --- | --- | --- |
| **Safety** | The solution does not | Per-file exception handling |
| directly control | ensures transformation |  |
| physical infrastructure failures are quarantined |  |  |
| or safety-critical | rather than silently |  |
| systems. However, | propagated. Output file |  |
| failure to process or | checksums (MD5/SHA-256) will |  |
| accurately transform | be validated |  |
| metering XML files | post-transformation before MDM |  |
| could affect billing | transfer. A daily processing |  |
| accuracy and downstream summary report is generated |  |  |
| MDM decisions. Data | for operational review. |  |
| integrity is therefore |  |  |
| treated as a |  |  |
| safety-adjacent |  |  |
| concern. |  |  |
| **Availability** | The Java application is No high-availability |  |
| a batch process invoked infrastructure is required. |  |  |
| once daily by the | The application is stateless |  |
| enterprise scheduler. | between runs. In the event of |  |
| It is not a | a failed run, the scheduler |  |
| continuously running | can re-invoke the application |  |
| service. Required | against the same inbound |  |
| availability is: | files. Agreed outage windows |  |
| operational readiness 7 to be confirmed with the |  |  |
| days per week, 365 days business and documented in the |  |  |
| per year, within the | operational runbook. |  |
| agreed processing |  |  |
| window (TBC with |  |  |
| business). Planned |  |  |
| maintenance outages |  |  |
| require 24 hours |  |  |
| notice. |  |  |
| **Disaster Recovery** The XML processing | Inbound .tar.gz archives are |  |
| pipeline supports a | retained on the FTP server |  |
| critical business | until the application |  |
| process (metering data | explicitly removes them |  |
| ingestion). DR | post-successful transfer to |  |
| classification and tier MDM. This provides a natural |  |  |
| to be confirmed against recovery point. In a DR event, |  |  |
| the T&I service | the application can be |  |
| catalogue. Indicative | re-executed on a standby |  |
| requirements: RTO — 4 server against the retained |  |  |
| hours (processing must | archives. DR runbook to be |  |
| resume within one | produced as part of deployment |  |
| business day); RPO — | activities. |  |
| 0 (no data loss |  |  |
| acceptable; all inbound |  |  |
| files retained on FTP |  |  |
| server until |  |  |
| successfully processed |  |  |
| and acknowledged). |  |  |
| **Backup** | Source code must be | Git repository with branch |
| version-controlled in | protection and mandatory code |  |
| the organisation\'s | review enforced via CI/CD |  |
| approved Git | pipeline. Configuration |  |
| repository. Application managed as code alongside the |  |  |
| configuration files | application. Quarantine |  |
| (excluding credentials) directory retention enforced |  |  |
| must be | via a scheduled cleanup job |  |
| version-controlled. | (files older than 30 days |  |
| Inbound archives are | archived to cold storage). |  |
| retained on the FTP | Logback log files rotated |  |
| server per the HES | daily and retained for 30 days |  |
| retention policy (to be on-host. |  |  |
| confirmed). Quarantined |  |  |
| files must be retained |  |  |
| for a minimum of 30 |  |  |
| days for investigation. |  |  |
| **Reliability** | The solution must | Per-file try/catch with |
| guarantee that no | explicit state tracking |  |
| inbound XML file is | (PENDING → TRANSFORMING → |  |
| silently lost. | TRANSFORMED → TRANSFERRING → |  |
| Acceptable loss | COMPLETE / FAILED). |  |
| conditions: none — | Configurable retry count and |  |
| every file must reach | backoff for FTP and MDM |  |
| one of two terminal | connections. Failed files |  |
| states: COMPLETE | moved to quarantine directory; |  |
| (successfully | never deleted. Processing |  |
| transferred to MDM) or | summary report includes |  |
| FAILED (quarantined | COMPLETE and FAILED counts. |  |
| with a logged error). | Non-zero exit code on any |  |
| Conversational state is FAILED files triggers |  |  |
| not applicable (batch | scheduler alert. |  |
| process). Resource |  |  |
| connections (FTP, MDM) |  |  |
| must be retried on |  |  |
| transient failure |  |  |
| before a file is marked |  |  |
| FAILED. |  |  |
| **Scalability** | Current production | Thread pool size and JVM heap |
| volume: 3,000 files × | are externalised configuration |  |
| 10 MB = \~29 GB per | parameters — no code change |  |
| day. Expected growth: | required to scale. Increasing |  |
| up to 5,000 files per | the thread pool size directly |  |
| day within 12 months. | increases throughput up to the |  |
| Peak load trigger: if | server\'s CPU and memory |  |
| the daily file count | ceiling. The Saxon Processor |  |
| exceeds 4,000 files, | is thread-safe and shared; it |  |
| the thread pool size | does not constrain horizontal |  |
| and JVM heap must be | scaling within the JVM. For |  |
| reviewed. Scalability | volumes beyond the |  |
| will be validated as | single-server capacity |  |
| part of the load | envelope, the application can |  |
| testing strategy. | be extended to partition |  |
| archives across parallel |  |  |
| invocations. |  |  |
| **Performance** | Load profile: 3,000 XML Two complementary mechanisms |  |
| files, each ≤10 MB, | drive performance improvement |  |
| processed within the | over the current state: (1) |  |
| agreed daily batch | Single JVM eliminates |  |
| window (TBC). | \~200--500ms JVM startup |  |
| Performance targets (to overhead per file, saving up |  |  |
| be validated during | to 25 minutes across 3,000 |  |
| performance testing): | files; (2) Controlled |  |
| 95th percentile — | multi-threading via |  |
| individual file | ExecutorService enables |  |
| transformation and | concurrent file processing, |  |
| transfer completed in ≤ replacing the unpredictable |  |  |
| 30 seconds; total daily shell process forking with a |  |  |
| run completed within | tunable parallel pipeline. |  |
| the processing window | Thread pool size is determined |  |
| at peak load (5,000 | during performance testing to |  |
| files). Absolute | maximise throughput within the |  |
| maximum: no single file server\'s resource envelope. |  |  |
| transformation may | Saxon Processor and compiled |  |
| exceed 120 seconds. | XsltExecutable are initialised |  |
| once and reused across all |  |  |
| threads. |  |  |
| **Capacity** | Application server: | JVM heap and thread pool size |
| existing hardware (spec are configuration parameters |  |  |
| to be confirmed with | tuned during performance |  |
| infrastructure). JVM | testing. Disk usage is bounded |  |
| heap: 4 GB initial | by the thread pool size (only |  |
| allocation (to be | files currently in-flight |  |
| validated under load). | occupy staging disk |  |
| Staging disk: minimum | simultaneously). Capacity |  |
| 30 GB headroom during | review to be triggered if |  |
| processing run (thread | daily volume exceeds 4,000 |  |
| pool size × 10 MB + | files. Infrastructure team to |  |
| overhead). FTP inbound | confirm server memory and disk |  |
| storage: sized by HES | specifications prior to |  |
| retention policy. | deployment. |  |
| Capacity monitoring |  |  |
| threshold: alert if |  |  |
| available staging disk |  |  |
| falls below 10 GB. |  |  |
| **Legal** | The solution processes | Saxon9pe licence review to be |
| metering data which may completed before development |  |  |
| be subject to privacy | commences (see Issue I1). |  |
| legislation (e.g. | Open-source library licences |  |
| Privacy Act 1988 / | (Apache Commons Compress, |  |
| applicable state | Apache Commons Net / JSch, |  |
| legislation) if | SLF4J, Logback) are Apache 2.0 |  |
| individual consumption | / MIT — compatible with |  |
| data is identifiable. | commercial use. Privacy impact |  |
| Saxon9pe is commercial | to be assessed with the |  |
| software — licence | organisation\'s privacy |  |
| terms must be confirmed officer if metering data is |  |  |
| for embedded use. All | individually identifiable. |  |
| third-party open-source |  |  |
| libraries must comply |  |  |
| with the |  |  |
| organisation\'s |  |  |
| approved licence |  |  |
| register. |  |  |
| **Maintainability** | The solution must be | Maven/Gradle project structure |
| maintainable by the | with standard Java |  |
| organisation\'s Java | conventions. All configuration |  |
| development team | externalised — no code |  |
| without specialist | change required for |  |
| knowledge of the | environment-specific settings. |  |
| replaced shell scripts. JUnit unit tests for all core |  |  |
| Code changes must be | components (decompressor, |  |
| deployable without | transformer, transfer client). |  |
| downtime. Mean time to | CI/CD pipeline enforces build, |  |
| implement a minor | test, and static analysis on |  |
| change (e.g. | every commit. No shell script |  |
| configuration update, | dependencies in the new |  |
| stylesheet path change) implementation. |  |  |
| must be less than one |  |  |
| business day. |  |  |
| **Standards** | The solution must | Code reviews enforce coding |
| adhere to: organisation standards compliance. Static |  |  |
| Java coding standards; | analysis (e.g. SonarQube, |  |
| OWASP secure coding | Checkstyle) integrated into |  |
| guidelines for Java; | the CI/CD pipeline. SLF4J used |  |
| Apache Commons library | as the logging facade; Logback |  |
| integration patterns; | as the implementation — no |  |
| SLF4J logging facade | direct logging framework |  |
| standard (no direct | dependencies in application |  |
| log4j/JUL references); | code. Saxon s9api used |  |
| Saxon9pe s9api usage | exclusively (no legacy Saxon6 |  |
| patterns as per | API). |  |
| Saxonica documentation. |  |  |
| **Monitoring** | Operations must be able Structured JSON log output to |  |
| to determine: whether | /var/log/xml-processor/ --- |  |
| the daily processing | consumable by the |  |
| run completed | organisation\'s log |  |
| successfully; how many | aggregation platform (e.g. |  |
| files were processed, | Splunk, ELK). Daily processing |  |
| completed, and failed; | summary report (JSON/CSV) |  |
| whether any files are | written on completion. |  |
| in the quarantine | Non-zero exit code on failure |  |
| directory awaiting | for scheduler alerting. |  |
| investigation; current | Quarantine directory monitored |  |
| application health | by a separate file-count alert |  |
| during a processing | (to be configured by the |  |
| run. | operations team). |  |
| **Auditing** | There are no | All audit events written to |
| interactive user | the structured JSON log. |  |
| sessions in this | Processing summary report |  |
| solution (batch | provides a per-run record. |  |
| process). Audit | Individual file state |  |
| requirements are | transitions logged at INFO |  |
| limited to: record of | level with file name and |  |
| each processing run | timestamp. Log files retained |  |
| (start time, end time, | for 30 days on-host and |  |
| file counts, outcome); | archived thereafter. Audit log |  |
| record of each file | entries must not contain |  |
| processed (file name, | metering data content — only |  |
| transformation status, | file names and status codes. |  |
| transfer status, |  |  |
| timestamp); record of |  |  |
| any errors or |  |  |
| exceptions encountered. |  |  |
| **Archiving** | Inbound .tar.gz | Post-processing cleanup |
| archives: retained on | removes successfully |  |
| FTP server per HES | transferred files from |  |
| retention policy (to be staging. A scheduled archival |  |  |
| confirmed; assumed 7 | job manages quarantine |  |
| days). Transformed XML | directory retention (30-day |  |
| files: removed from | online, then cold storage). |  |
| outbound staging after | Processing reports retained in |  |
| confirmed MDM transfer. /data/reports/ with a rolling |  |  |
| Quarantined files: | 12-month online window. |  |
| retained on-host for 30 Archive format: |  |  |
| days, then moved to | gzip-compressed originals. |  |
| cold storage archive. | Retrieval SLA for archived |  |
| Processing summary | quarantine files: next |  |
| reports: retained for | business day. |  |
| 12 months online, then |  |  |
| archived. |  |  |
| **Reporting** | A daily processing | Summary report generated by |
| summary report is | the application at the end of |  |
| required. Report | each run and written to |  |
| content: run date/time, /data/reports/ as a JSON file. |  |  |
| total files received, | A CSV variant may be generated |  |
| total files | for business-owner |  |
| successfully | consumption. Reports are not |  |
| transformed, total | user-customisable in the |  |
| files successfully | initial version. No data |  |
| transferred to MDM, | warehouse integration |  |
| total files quarantined required. Reports accessible |  |  |
| (failed), list of | via the application server |  |
| quarantined file names | filesystem; distribution to |  |
| with error reason. | stakeholders via email or |  |
| Report audience: | scheduled report runner (TBC |  |
| operations team and | with operations). |  |
| business owner. |  |  |
| **Usability** | The solution has no | Exit code conventions |
| graphical user | documented in the operational |  |
| interface. The | runbook (0 = success, 1 = |  |
| operational interface | partial failure with |  |
| is: command-line | quarantined files, 2 = fatal |  |
| invocation by the | failure). Log output at INFO |  |
| scheduler; exit codes | level for normal operation; |  |
| for scheduler | ERROR level for file and |  |
| integration; log files | connection failures; WARN for |  |
| for operational | retried operations. Summary |  |
| diagnosis; daily | report format to be agreed |  |
| summary report for | with the operations team |  |
| business review. No | during UAT. |  |
| help system is |  |  |
| required. |  |  |
| **Documentation** | The following | Documentation produced and |
| documentation must be | stored in the project Git |  |
| produced as part of the repository alongside the |  |  |
| project: this Solution | application code. Operational |  |
| Architecture Document; | Runbook reviewed and signed |  |
| a Technical Design | off by the operations team |  |
| Document | before production cutover. |  |
| (component-level | JavaDoc generated as part of |  |
| detail); JavaDoc for | the CI/CD pipeline build |  |
| all public classes and | artefact. This SAD to be |  |
| methods; an Operational maintained and updated to |  |  |
| Runbook (deployment, | reflect any design changes |  |
| startup, shutdown, | approved during development. |  |
| common failure |  |  |
| scenarios, quarantine |  |  |
| management); a |  |  |
| Performance Test |  |  |
| Report. |  |  |
| **Extendibility** | The solution must | Transformer, decompressor, and |
| accommodate future | transfer components are |  |
| enhancements without | implemented as discrete |  |
| architectural rework, | interfaces with injectable |  |
| including: support for | implementations. New |  |
| additional XSLT | stylesheet configurations can |  |
| stylesheets or | be added via the configuration |  |
| transformation rules; | file. Additional transfer |  |
| support for additional | targets can be implemented as |  |
| inbound archive | new TransferClient interface |  |
| formats; support for | implementations without |  |
| additional outbound | modifying the core pipeline. |  |
| transfer targets beyond Interface contracts defined |  |  |
| the current MDM system. and documented in JavaDoc. |  |  |
| **Reusability** | The decompression, | Core components (Decompressor, |
| transformation, and | XsltTransformer, |  |
| transfer components | TransferClient) defined as |  |
| must be designed for | Java interfaces with |  |
| potential reuse in | implementations injected via a |  |
| other pipeline | lightweight DI pattern |  |
| solutions within the | (constructor injection). |  |
| organisation. Component Components published as a |  |  |
| interfaces must be | shared internal library (Maven |  |
| well-defined and | artefact in the |  |
| decoupled from this | organisation\'s |  |
| specific use case. | Nexus/Artifactory repository) |  |
| for reuse in future projects. |  |  |
| Entity model aligned with the |  |  |
| organisation\'s canonical |  |  |
| metering data model (TBC). |  |  |
| **Supportability** | The solution must be | All error conditions produce a |
| supportable by the | structured log entry with: |  |
| operations team for | error type, file name, stack |  |
| day-to-day issues and | trace summary, and suggested |  |
| by the development team remediation action. Quarantine |  |  |
| for bug fixes and | directory provides a physical |  |
| enhancements. Common | artefact for failed-file |  |
| failure scenarios must | investigation. Layered |  |
| be diagnosable from | architecture (pipeline |  |
| logs alone without | orchestrator → component |  |
| requiring code-level | interfaces → implementations) |  |
| debugging in | means changes are localised. |  |
| production. | Code structured for |  |
| refactoring — single |  |  |
| responsibility per class, |  |  |
| dependency injection, no |  |  |
| static state. |  |  |


## 7. Integration Architecture
### 7.1 System Dependency Model
The Java application sits between the FTP server (inbound) and the MDM
system (outbound). It has no synchronous runtime dependency on the Head
End System — files are retrieved from the FTP staging area.

**Figure 9 — Integration Architecture: System Dependency Model**

![Integration Architecture — System Dependency
Model](media/9b56ef7d652a0730d41f60a64c6ed360183470fc.png "Integration Architecture — System Dependency Model"){width="6.5in"
height="2.21875in"}

Figure 9 shows the system dependency model. The Java XML Processor is
the only active component — it polls the FTP Server for inbound
archives and pushes transformed XML to the MDM System. The Head End
System has no direct interface to the Java application.


| **System** | **Direction** | **Protocol** | **Notes** |
| --- | --- | --- | --- |
| FTP Server | Inbound | FTP (mput bulk | Java application polls |
| transfer) | and retrieves .tar.gz |  |  |
| archives |  |  |  |
| Head End System | Upstream | N/A | Delivers archives to |
| (indirect) | FTP server; no direct |  |  |
| interface to Java app |  |  |  |
| MDM System | Outbound | FTP (mput) | Java application |
| pushes transformed XML |  |  |  |
| files |  |  |  |


### 7.2 Software Systems
#### 7.2.1 Software System: Java XML Processing Application
New standalone Java application. Manages the end-to-end pipeline from
FTP inbound retrieval through XSLT transformation to MDM outbound
transfer. Deployed as an executable JAR triggered by the enterprise
scheduler.

#### 7.2.2 Software System: MDM (Meter Data Management)
Existing target system. Receives transformed XML files delivered via FTP
mput from the Java application. No changes to the MDM system are in
scope.

#### 7.2.3 Software System: FTP Server
Existing intermediary. Receives .tar.gz archives from the Head End
System and stages them for collection by the processing application. No
changes to the FTP server are in scope.

### 7.3 Integration
#### 7.3.1 Integration Context 1 — FTP Server to Java Application

| **Attribute** | **Detail** |
| --- | --- |
| Direction | Inbound to Java Application |
| Protocol | FTP or SFTP (to be confirmed with |
| infrastructure) |  |
| Data Format | Archives (.tar.gz) containing XML files |
| Trigger | Scheduled (daily); application connects and |
| retrieves new archives |  |
| Error Handling | If FTP connection fails, application exits with |
| non-zero code and logs error; scheduler handles |  |
| retry |  |


#### 7.3.2 Integration Context 2 — Java Application to MDM System

| **Attribute** | **Detail** |
| --- | --- |
| Direction | Outbound from Java Application |
| Protocol | FTP — mput bulk transfer (Apache Commons Net |
| FTPClient) |  |
| Data Format | Transformed XML files |
| Trigger | Per-file, after successful transformation |
| Error Handling | Failed transfers are retried (configurable |
| retry count); persistent failures quarantine |  |
| the file and log an alert |  |


## 8. Information Architecture
### 8.1 Logical Database Model
The Java application is stateless with respect to persistent storage.
There is no application database. Processing state is managed in-memory
during execution. The following file-system artefacts represent the
application\'s information footprint:


| **Artefact** | **Location** | **Description** |
| --- | --- | --- |
| Inbound archives | /data/inbound/ | Received .tar.gz files awaiting |
| processing |  |  |
| Processing staging | /data/staging/ | Extracted XML files during |
| transformation |  |  |
| Transformed output | /data/outbound/ | Transformed XML files pending |
| MDM transfer |  |  |
| Quarantine | /data/quarantine/ | Files that failed |
| transformation or transfer |  |  |
| Application logs | /var/log/xml-processor/ | Structured JSON log files |
| Processing report | /data/reports/ | Daily summary report (JSON/CSV) |


### 8.2 Message Design
#### 8.2.1 Message: Inbound XML (Raw)
Source: Head End System (via FTP). Format: XML, delivered as files
within .tar.gz archives. Size: approximately 10 MB per file. Structure:
defined by the Head End System schema (no changes in scope).

#### 8.2.2 Message: Transformed XML (MDM Format)
Target: MDM System. Format: XML post-XSLT transformation. Size: variable
(dependent on stylesheet output). Structure: defined by the MDM ingest
schema (no changes in scope).

### 8.3 Information Storage
Files are transient. Inbound archives are removed (or archived per
retention policy) after successful processing. Transformed files are
removed after successful MDM transfer. The quarantine directory is the
only persistent failure state and must be monitored.

### 8.4 Key Data Requirements
-   Every inbound XML file must produce exactly one transformed output
    file

-   No data may be silently dropped; all failures must be logged and
    quarantined

-   File naming conventions must be preserved through the pipeline to
    ensure traceability

-   Processing timestamps must be captured in the summary report for
    audit purposes

### 8.5 Key Data Constraints
-   Total daily inbound volume: \~3,000 files × 10 MB = \~29 GB

-   Staging directory must have sufficient disk headroom for peak
    concurrent processing (thread pool size × 10 MB)

-   Log files must be rotated daily and retained for a minimum of 30
    days

## 9. Security Architecture
### 9.1 Key Security Requirements
-   Authentication credentials for FTP and MDM must be securely stored
    and must not appear in application logs, configuration files, or
    source code

-   File transfers must use encrypted transport protocols (SFTP or FTPS)
    for inbound FTP retrieval where supported. Outbound MDM transfer
    uses FTP mput; network-level controls (VPN or private VLAN) must be
    confirmed as a compensating control for transport security

-   The application must run under a dedicated service account with the
    minimum required filesystem and network permissions

-   Transformed XML files must not be accessible to unauthorised users
    during staging

### 9.2 Key Security Constraints
-   The application server must be behind the organisation\'s perimeter
    firewall

-   Outbound connections to the MDM system must be permitted by the
    existing firewall rules (to be confirmed with the network team)

-   The Saxon9pe licence key (if required) must be treated as a secret
    and stored accordingly

### 9.3 Security Policies and Procedures
-   Credentials must be stored in an approved secrets management
    solution (e.g. HashiCorp Vault, environment variables injected by
    the scheduler, or an encrypted properties file with restricted read
    permissions)

-   The application\'s service account must be reviewed annually as part
    of the organisation\'s access review process

-   Any security vulnerability identified in a dependency library must
    be remediated within the organisation\'s standard patching SLA

## 10. Technical Architecture
### 10.1 Deployment Model
The Java application is deployed as a self-contained executable JAR on
the existing application server. The deployment model is as follows:


| **Aspect** | **Detail** |
| --- | --- |
| Deployment Unit | Executable JAR (e.g. xml-processor-1.0.0.jar) |
| Packaging | Maven or Gradle; JAR includes all dependencies |
| (fat/uber JAR) or uses a lib/ directory |  |
| Invocation | cron job or enterprise scheduler: java -Xmx4g |
| -jar xml-processor.jar |  |
| Configuration | External configuration file |
| (application.properties or YAML) and/or |  |
| environment variables |  |
| Environments | Development, Test/UAT, Production |
| Logging output | /var/log/xml-processor/ — rotated daily via |
| Logback RollingFileAppender |  |


### 10.2 New Hardware Profiles
No new hardware is required. The solution is designed to run on the
existing application server. The following JVM tuning is recommended as
a starting point and must be validated during performance testing:


| **Parameter** | **Recommended | **Rationale** |
| --- | --- | --- |
| Starting Value** |  |  |
| -Xmx | 4 GB | Accommodates Saxon processor, |
| thread pool buffers, and |  |  |
| in-flight XML content |  |  |
| -Xms | 1 GB | Reduces GC pressure from heap |
| resizing at startup |  |  |
| Thread pool size | 8--16 threads | To be tuned during |
| performance testing based on |  |  |
| CPU core count |  |  |
| GC algorithm | G1GC (default Java | Suitable for mixed |
| 11+) | short-lived and longer-lived |  |
| object patterns |  |  |


### 10.3 Network Model
The network topology is unchanged from the current state. The Java
application communicates over the same network paths currently used by
the shell scripts:

-   Inbound: Application server → FTP Server (internal network)

-   Outbound: Application server → MDM System (internal network / DMZ,
    subject to firewall rules)

-   No external internet access is required by the application

## 11. Application Architecture
### 11.1 User Interface Logical Design
The Java application has no graphical or web-based user interface.
Interaction is via:

-   Command-line invocation by the scheduler

-   Exit codes (0 = success, non-zero = failure) for scheduler
    integration

-   Structured log output for operations monitoring

-   Daily processing summary report (JSON or CSV) written to the reports
    directory

### 11.2 Interaction Models
The application follows a batch processing model. The interaction
sequence is:


| **Step** | **Actor** | **Action** |
| --- | --- | --- |
| 1 | Scheduler | Invokes java -jar xml-processor.jar at the |
| configured daily time |  |  |
| 2 | Application | Connects to FTP server; retrieves new .tar.gz |
| archives |  |  |
| 3 | Application | Decompresses each archive; extracts XML files to |
| staging directory |  |  |
| 4 | Application | Submits XML files to thread pool for concurrent |
| XSLT transformation |  |  |
| 5 | Saxon9pe | Transforms each XML file using the configured |
| (embedded) | stylesheet |  |
| 6 | Application | Transfers each transformed file to the MDM |
| system |  |  |
| 7 | Application | Writes summary report; exits with appropriate |
| exit code |  |  |
| 8 | Scheduler | Reads exit code; triggers alert if non-zero |


### 11.3 State Models
Each XML file progresses through the following states during processing:

**Figure 10 — File Processing State Model**

![File Processing State
Model](media/7ebdd954447678bc6cf0b3ca14a647316e82c338.png "File Processing State Model"){width="6.5in"
height="2.1354166666666665in"}

Figure 10 illustrates the state machine for individual file processing.
Every file enters at PENDING and must reach one of two terminal states

| --- COMPLETE (double ring) or FAILED (single ring). No silent loss is |
| --- |
| possible; the FAILED state triggers quarantine and alerting. |

  **State**         **Description**

  PENDING           File has been extracted from the archive and queued
                    for transformation

  TRANSFORMING      File is currently being processed by a Saxon
                    transformer thread

  TRANSFORMED       Transformation completed successfully; file awaiting
                    MDM transfer

  TRANSFERRING      File is being transferred to the MDM system

  COMPLETE          File has been successfully transferred to MDM; source
                    file cleaned up

  FAILED            File encountered an error during transformation or
                    transfer; moved to quarantine

| State transitions are logged at each stage. The processing summary |
| --- |
| report includes counts for each terminal state (COMPLETE, FAILED). |
| ## Appendix A — Requirements Mapping |
| **A.1 Mapping to Requirements** |

  **Requirement**               **Source**          **Section Addressed**

  Replace shell scripts         Project brief       3.1, 3.2, 5.3
  performing .tar.gz                                
  decompression                                     

  Replace shell scripts         Project brief       3.1, 5.3, 7.3.1
  performing XSLT                                   
  transformation                                    

  Replace shell scripts         Project brief       3.1, 5.3, 7.3.2
  performing MDM file transfer                      

  Single JVM instance per       Project brief —   5.3, 6, 10.1
  execution (not per file)      CPU reduction       

  Native Saxon9pe Java API      Project brief       3.1, 3.4, 5.3
  integration                                       

  Handle 3,000 × 10 MB files    Project brief —   6, 10.2
  per day                       production volumes  

  Reduce CPU utilisation during Project brief —   2.1, 2.3, 5.3
  processing window             business driver     

  Secure credential handling    Security            9.1, 9.3
                                requirement         

  Maintainable, testable        Non-functional      6
  codebase                      requirement         

  No changes to HES, FTP        Scope constraint    2.2, 7.1
  server, or MDM interfaces                         
  ----------------------------- ------------------- ---------------------
