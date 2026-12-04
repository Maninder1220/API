# Business AI Platform --- Cloud Architecture & Core Concepts

**Architecture baseline:** CPU-first, cloud-hosted, multilingual
business AI service\
**Initial workload:** 5 concurrent users\
**Growth objective:** 10--100 concurrent users\
**Languages:** Hindi, Marathi, English\
**Inputs:** Text, voice recordings, images\
**Outputs:** Text and generated speech\
**Initial AI compute:** One dedicated CPU/RAM VM; GPU is a future
option\
**Application stack:** HTML/CSS/JavaScript, Rust/Axum,
PostgreSQL/pgvector, object storage

------------------------------------------------------------------------

## 1. Architecture goals and constraints

The platform should:

1.  Accept customer requests through a browser interface.
2.  Authenticate customers and enforce tenant-level authorization.
3.  accept text, audio and image input.
4.  Route each request to the appropriate AI capability.
5.  Return text, audio, or both.
6.  Store business records and conversation metadata in PostgreSQL.
7.  Store large binary objects (images, audio, generated media) in
    object storage.
8.  Keep AI inference on a dedicated private compute server.
9.  Scale the application tier independently from the AI inference tier.
10. Keep the first deployment operationally simple.

### Critical distinction: users, requests and inference concurrency

Five concurrent users does not necessarily mean five simultaneous model
generations. A user may be uploading an image, waiting, reading a
response, or sending another request. Measure:

-   concurrent logged-in users;
-   requests arriving per second;
-   simultaneous active inference jobs;
-   audio duration and image size;
-   queue wait time;
-   model execution time;
-   response size.

A 30-second target must be measured end-to-end at a defined percentile
(for example, P95), with a defined maximum audio duration and image
size. It cannot be guaranteed from CPU/RAM specifications alone.

------------------------------------------------------------------------

## 2. Four architectural domains

### 2.1 Presentation layer

**Responsibility:** Human interaction.

Components:

-   HTML for document structure.
-   CSS for layout and responsive presentation.
-   JavaScript for browser interactions, audio recording, upload flow
    and API calls.
-   Browser microphone permission and media APIs.
-   HTTPS communication with the backend.

The frontend should not contain model credentials, database credentials,
cloud service-account keys, or direct access to private inference
endpoints.

### 2.2 Application layer

**Responsibility:** Business rules and request coordination.

Recommended components:

-   Rust and Axum for HTTP APIs.
-   Authentication and authorization.
-   Tenant/customer isolation.
-   Input validation and upload authorization.
-   Language preference and request metadata.
-   AI request orchestration.
-   Job state management.
-   Database access.
-   Rate limiting and quotas.
-   Response delivery.

The application layer should call inference services through stable
internal API contracts. It should not depend on the internal
implementation of llama.cpp, CTranslate2 or PyTorch.

### 2.3 AI inference layer

**Responsibility:** Model execution.

Initial model/runtime mapping:

  -----------------------------------------------------------------------
  Capability              Model candidate         Runtime
  ----------------------- ----------------------- -----------------------
  Text generation         Qwen3-4B Instruct,      llama.cpp
                          compatible quantization 

  Image understanding     Qwen2.5-VL-3B,          llama.cpp multimodal
                          supported               support
                          GGUF/multimodal build   

  Speech-to-text          Faster-Whisper Small,   CTranslate2
                          INT8                    

  Text-to-speech          Selected Indic-TTS      Its supported PyTorch
                          checkpoint              runtime
  -----------------------------------------------------------------------

Treat these as candidates, not guaranteed production choices. Verify
model checkpoint licensing, CPU support, runtime compatibility, memory
use, quality and latency before deployment.

The AI server should have private network access only. Do not expose
model-serving ports directly to the public internet.

### 2.4 Data layer

**PostgreSQL** - Users, tenants and roles. - Conversation and message
metadata. - Request/job state. - Billing/usage metadata. - Object
references and lifecycle metadata. - Business configuration.

**pgvector** - Embeddings stored inside PostgreSQL. - Similarity search
for retrieval-augmented generation (RAG). - It is a PostgreSQL
extension, not a separate database server.

**Object storage** - Original audio recordings. - Uploaded images. -
Generated audio. - Generated images and documents.

Use Cloud Storage for the initial GCP deployment if managed storage is
preferred. RustFS can be an alternative when self-hosted S3-compatible
object storage is a requirement. Do not run both without a concrete
need.

------------------------------------------------------------------------

## 3. Logical architecture diagram

``` mermaid
flowchart TB
    U[Customers: browser / mobile browser]
    DNS[Domain and HTTPS]
    CDN[Static frontend hosting + CDN]
    FE[HTML / CSS / JavaScript]
    API[Cloud Run: Rust / Axum API]
    AUTH[Authentication, tenant authorization, rate limits]
    ORCH[Request orchestrator and job state]
    Q[Queue / job broker]
    DB[(Cloud SQL: PostgreSQL)]
    VEC[(pgvector extension)]
    OBJ[(Cloud Storage: images and audio)]
    VPC[Private VPC connectivity]
    AI[Dedicated AI Compute Engine VM]
    LLM[llama.cpp: text and vision]
    ASR[CTranslate2: Faster-Whisper]
    TTS[PyTorch: Indic TTS]
    OBS[OpenTelemetry + SigNoz / Cloud Monitoring]

    U --> DNS
    DNS --> CDN
    CDN --> FE
    FE -->|HTTPS API| API
    API --> AUTH
    AUTH --> ORCH
    ORCH --> DB
    DB --- VEC
    FE -->|authorized upload| OBJ
    ORCH --> OBJ
    ORCH --> Q
    Q --> VPC
    VPC --> AI
    AI --> LLM
    AI --> ASR
    AI --> TTS
    LLM --> AI
    ASR --> AI
    TTS --> AI
    AI --> VPC
    VPC --> ORCH
    ORCH --> API
    API --> FE
    API -. telemetry .-> OBS
    AI -. telemetry .-> OBS
    DB -. telemetry .-> OBS
```

This is a logical view. Actual network paths and supported
ingress/egress modes must be configured explicitly.

------------------------------------------------------------------------

## 4. Infrastructure planes

Use separate infrastructure modules and deployment lifecycles.

### 4.1 Edge and presentation plane

Responsibilities:

-   DNS and TLS.
-   Static asset delivery.
-   CDN caching.
-   Public entry point.
-   Basic request protection where configured.

GCP candidate services:

-   Cloud Storage for static assets.
-   Cloud CDN for caching.
-   External Application Load Balancer when a unified HTTPS entry point,
    custom routing, or Cloud CDN integration requires it.

The static frontend does not need a continuously running VM.

### 4.2 Application plane

GCP candidate: Cloud Run.

Run the Rust API as a stateless container. Store durable state in
PostgreSQL and object storage, not in the container filesystem or
process memory.

Cloud Run can scale instances based on request concurrency and CPU
utilization. Configure minimum and maximum instances intentionally.
Start with conservative concurrency and a maximum instance limit; tune
using load tests.

Important: - Cloud Run scaling is not AI capacity scaling. - A new API
instance must not create unlimited AI jobs. - API concurrency and
inference concurrency are separate controls. - Keep request handlers
short when work can be asynchronous. - Use a job status endpoint or
server-sent events/WebSocket for long-running work.

Suggested initial API settings are hypotheses for testing, not final
sizing: - 1--2 vCPU per instance. - 2--4 GB RAM per instance. - Minimum
instances: 1 if warm capacity is needed. - Maximum instances: start with
a small cost-protection limit such as 3--5. - Set request concurrency
based on API behavior and load testing. - Set an explicit request
timeout appropriate to the synchronous API paths.

### 4.3 AI inference plane

GCP candidate: one Compute Engine VM with CPU and RAM only.

Initial sizing hypothesis: - 16 vCPU. - 64 GB RAM. - SSD/NVMe-backed
persistent disk sized for model files, temporary work and logs. - No
public IP if private connectivity can be arranged. - Dedicated service
identity with minimum permissions. - Host firewall and VPC firewall
allow only required internal sources and ports.

This VM is a fixed-capacity resource initially. Do not autoscale it with
the API tier.

Run separate inference processes/containers for: - llama.cpp text
model. - llama.cpp multimodal vision model, if supported by the selected
build/checkpoint. - Faster-Whisper/CTranslate2. - Indic-TTS/PyTorch.

Separate processes give independent memory limits, health checks,
restart behavior and queue limits. They still share the VM's CPU and
RAM, so they are not independent capacity pools.

Do not assume that 16 vCPU/64 GB will meet a 30-second target. Benchmark
real Hindi, Marathi and English inputs, actual audio durations, image
sizes and five simultaneous jobs. The vision and TTS workloads may
compete heavily for CPU and memory bandwidth.

### 4.4 Data plane

GCP candidate services:

-   Cloud SQL for PostgreSQL.
-   pgvector extension in the PostgreSQL instance, where supported by
    the selected Cloud SQL PostgreSQL version.
-   Cloud Storage for media.
-   Secret Manager for secrets.

Starting database size must be validated against expected records,
connection count, query patterns and availability requirements. A small
managed instance can be sufficient for an early pilot, but it must be
monitored and upgraded deliberately.

Use database connection pooling in the Rust service. Autoscaling
application instances can multiply database connections. Calculate a
global connection budget:

`maximum API instances × pool size per instance + worker connections + admin/monitoring reserve`

Keep that total below the database connection limit with headroom.

------------------------------------------------------------------------

## 5. Network architecture and trust boundaries

Create a dedicated VPC for the platform, with appropriate subnets and
firewall rules.

``` mermaid
flowchart TB
    INTERNET[Public Internet]
    LB[HTTPS Load Balancer / CDN]
    RUN[Cloud Run Rust API]
    VPC[VPC network]
    AI[AI VM: private address]
    SQL[Cloud SQL: private IP]
    GCS[Cloud Storage API]
    SM[Secret Manager]

    INTERNET --> LB
    LB --> RUN
    RUN -->|Direct VPC egress| VPC
    VPC -->|allow only required ports| AI
    VPC --> SQL
    RUN --> GCS
    RUN --> SM
```

Important networking concepts:

**VPC:** A logically isolated cloud network.

**Subnet:** An IP address range in a VPC, usually associated with a
region.

**Private IP:** An address used for internal communication rather than
direct public internet access.

**Firewall rule:** Controls which traffic can reach a VM or network
target.

**Ingress:** Traffic entering a service.

**Egress:** Traffic leaving a service.

**Direct VPC egress:** A Cloud Run networking option for sending
outbound traffic into a VPC without a Serverless VPC Access connector.
Check current regional and service support.

**Private Service Access / private services connectivity:** A networking
pattern used by supported managed services, including Cloud SQL private
IP configurations.

Security principles: 1. No public AI inference port. 2. Only the
application service identity/network path can call the AI VM. 3. Cloud
SQL should not be publicly reachable for normal application traffic. 4.
Use TLS for external traffic and secure internal paths as appropriate.
5. Use IAM service identities, not long-lived service-account keys. 6.
Store secrets in Secret Manager. 7. Apply least privilege and separate
identities for API, AI VM and deployment. 8. Restrict egress where
practical. 9. Log security-relevant events without logging passwords,
tokens, raw customer audio or sensitive prompt content.

------------------------------------------------------------------------

## 6. Request lifecycle: text input

``` mermaid
sequenceDiagram
    participant C as Customer browser
    participant API as Rust API
    participant DB as PostgreSQL
    participant AI as AI VM / llama.cpp

    C->>API: HTTPS text request
    API->>API: Authenticate, authorize, validate
    API->>DB: Create request and message metadata
    API->>AI: Private inference request
    AI->>AI: Tokenization and model inference
    AI-->>API: Generated text
    API->>DB: Store result and usage metadata
    API-->>C: Text response
```

The browser talks to the Rust API. It never talks directly to the model
server.

------------------------------------------------------------------------

## 7. Request lifecycle: voice input and voice output

``` mermaid
sequenceDiagram
    participant C as Customer browser
    participant API as Rust API
    participant OBJ as Object storage
    participant ASR as Faster-Whisper
    participant LLM as Qwen / llama.cpp
    participant TTS as Indic-TTS
    participant DB as PostgreSQL

    C->>API: Request upload authorization
    API-->>C: Short-lived upload authorization
    C->>OBJ: Upload audio
    C->>API: Submit object reference and request
    API->>DB: Create job record
    API->>ASR: Audio object / accessible input
    ASR-->>API: Transcribed text and language metadata
    API->>LLM: Prompt and business context
    LLM-->>API: Text answer
    API->>TTS: Text and target voice/language
    TTS-->>API: Generated audio
    API->>OBJ: Store generated audio
    API->>DB: Update job and message records
    API-->>C: Text, audio reference and job status
```

For long-running work, make the request asynchronous: - API returns a
job ID. - Worker processes the job. - Browser polls a status endpoint or
receives an event. - Result becomes available when completed.

A 30-second target should be measured from the user's submit action to
the usable result, including upload, queueing, ASR, LLM, TTS and
delivery.

------------------------------------------------------------------------

## 8. Request lifecycle: image input

``` mermaid
sequenceDiagram
    participant C as Customer browser
    participant API as Rust API
    participant OBJ as Object storage
    participant VL as Qwen VL / llama.cpp
    participant LLM as Qwen text model
    participant TTS as Indic-TTS
    participant DB as PostgreSQL

    C->>API: Request image upload authorization
    API-->>C: Short-lived upload authorization
    C->>OBJ: Upload image
    C->>API: Submit image reference and question
    API->>DB: Create request record
    API->>VL: Image plus question/context
    VL-->>API: Visual understanding
    API->>LLM: Prepare explanation in requested language
    LLM-->>API: Hindi/Marathi/English text
    opt Voice response requested
        API->>TTS: Generate speech
        TTS-->>API: Audio result
        API->>OBJ: Store generated audio
    end
    API->>DB: Save result metadata
    API-->>C: Text and optional audio
```

Image and audio uploads should have: - maximum size; - allowed MIME
types; - content validation; - malware/security scanning where
appropriate; - retention and deletion policy; - tenant ownership
checks; - short-lived access URLs.

Never trust a filename or browser-supplied MIME type as proof of file
content.

------------------------------------------------------------------------

## 9. Queueing and backpressure

The API tier can scale much faster than a fixed CPU inference server.
Therefore, the system needs an explicit inference admission-control
mechanism.

Recommended conceptual flow:

``` mermaid
flowchart TD
    A[Authenticated request] --> B{Validate quota and payload}
    B -->|Rejected| X[Return clear error]
    B -->|Accepted| C[Create job record]
    C --> D[Bounded inference queue]
    D --> E{Worker capacity available?}
    E -->|Yes| F[Dispatch to appropriate model]
    E -->|No| G[Wait within queue deadline]
    G --> E
    F --> H[Store result]
    H --> I[Mark job complete]
    I --> J[Notify / return result]
```

The coordinator should enforce: - global maximum active inference
jobs; - per-model worker limits; - per-tenant request limits; - maximum
queue length; - queue deadline and job deadline; - cancellation; -
retries only for safe/idempotent operations; - dead-letter handling for
repeatedly failing jobs.

Redis can be used for a queue and short-lived coordination if you are
prepared to operate it. Google Cloud Pub/Sub is a managed alternative
for asynchronous messaging. Do not introduce both without a clear use
case.

A queue does not create compute capacity. It smooths bursts and makes
overload controlled and visible.

------------------------------------------------------------------------

## 10. Scaling model

### Application tier

Scale Cloud Run instances based on observed request load, CPU and
concurrency. Set minimum and maximum instances for warm capacity and
cost control.

Cloud Run autoscaling does not mean every request will be processed
instantly. When the configured maximum is reached, requests can wait or
fail. Monitor pending requests, latency and 429/5xx responses.

### Database tier

Scale vertically first: - CPU; - memory; - storage; - IOPS/throughput
where applicable.

Then consider read replicas for read-heavy workloads. Do not shard
early.

### AI tier

Keep one fixed AI VM initially: - measure per-model latency and
throughput; - cap active jobs; - optimize quantization and input
sizes; - upgrade CPU/RAM if justified; - move selected models to GPU
only when measurements support it.

A single AI VM is a single point of failure. Back up model artifacts and
configuration, automate VM recreation, and define recovery expectations.
Add a standby or second inference server only when availability
requirements justify the cost.

------------------------------------------------------------------------

## 11. Storage and data ownership

Suggested data separation:

  Data                                 Storage
  ------------------------------------ ------------------------
  User and tenant records              PostgreSQL
  Conversations and message metadata   PostgreSQL
  Job status and request metadata      PostgreSQL
  Embeddings                           pgvector in PostgreSQL
  Uploaded images                      Cloud Storage
  Original audio                       Cloud Storage
  Generated speech                     Cloud Storage
  Generated images                     Cloud Storage
  Temporary job state                  Redis or queue system
  Logs and metrics                     Observability platform

Store object references, not large binary files, in PostgreSQL.

A database record might store: - tenant ID; - user ID; - object key; -
MIME type; - byte size; - checksum; - upload time; - retention status; -
processing status.

Use opaque object keys. Avoid putting customer names, phone numbers or
other personal information into object paths.

------------------------------------------------------------------------

## 12. Security architecture and tenant isolation

Because this is a business service, multi-tenancy must be designed early
even if the first pilot has only one business.

Core concepts:

**Authentication:** Proves who the user is.

**Authorization:** Determines what that user may do.

**Tenant isolation:** Prevents one business/customer from accessing
another tenant's records.

**RBAC:** Role-based access control, such as owner, administrator, staff
and customer.

**Service identity:** A workload identity used by a service to access
other cloud resources.

**Secret management:** Central storage and controlled access to API
secrets, credentials and signing keys.

**Signed URL:** A time-limited URL granting a specific operation on an
object. Anyone holding the URL can use it while valid, so protect it
like a temporary credential.

Every database query involving tenant-owned data should enforce tenant
ownership. Do not rely on frontend filtering.

Consider PostgreSQL row-level security as an additional enforcement
layer, but test connection pooling and session context carefully.

------------------------------------------------------------------------

## 13. Observability and operational knowledge

Use OpenTelemetry instrumentation across the Rust API, workers and
inference services. Export telemetry to SigNoz or another selected
observability backend.

Measure each stage separately:

  Metric                            Why it matters
  --------------------------------- -------------------------------------
  API request latency               User-facing application performance
  Upload duration                   Network and media bottlenecks
  Queue wait time                   Inference capacity pressure
  ASR duration / real-time factor   Speech workload performance
  LLM time to first token           Perceived text response speed
  LLM tokens per second             Generation throughput
  Vision inference duration         Image workload cost
  TTS real-time factor              Speech generation speed
  CPU utilization per process       CPU bottlenecks
  RAM and swap                      Memory pressure
  Database connections              Connection exhaustion risk
  P50/P95/P99 latency               Typical and tail performance
  Error and timeout rates           Reliability

Use trace IDs and job IDs to correlate one customer request across API,
queue, AI inference, storage and database.

Do not put raw audio, images, access tokens, passwords or sensitive
prompt content into ordinary application logs.

------------------------------------------------------------------------

## 14. Reliability and failure domains

Understand these terms:

**Failure domain:** A component or infrastructure boundary whose failure
affects a set of services.

**Single point of failure (SPOF):** One component whose failure stops a
critical capability.

**High availability (HA):** Design that continues service despite
certain failures.

**Recovery time objective (RTO):** How long recovery may take.

**Recovery point objective (RPO):** How much data loss, measured in
time, is acceptable.

Initial SPOFs: - one AI VM; - one database instance if HA is not
enabled; - one queue service if self-hosted without redundancy; - one
cloud region.

For an initial pilot, explicitly accept the single-AI-VM trade-off,
automate recovery and keep model/configuration artifacts backed up.
Define RTO/RPO before promising production availability.

------------------------------------------------------------------------

## 15. Important architectural decisions

  -----------------------------------------------------------------------
  Decision                Initial recommendation  Reason
  ----------------------- ----------------------- -----------------------
  Frontend                Static HTML/CSS/JS      No frontend VM to
                          hosting                 maintain

  API                     Rust/Axum on Cloud Run  Stateless and
                                                  independently scalable

  Database                Cloud SQL PostgreSQL    Managed relational
                                                  database

  Vector search           pgvector extension      Avoid separate vector
                                                  database initially

  Media storage           Cloud Storage           Managed object storage

  AI compute              One fixed Compute       Predictable initial
                          Engine CPU VM           capacity

  AI networking           Private VPC path        No public inference
                                                  endpoint

  Queue                   Pub/Sub or Redis,       Controlled asynchronous
                          choose one              work

  Monitoring              OpenTelemetry + SigNoz  End-to-end visibility

  Infrastructure          OpenTofu modules        Reproducible
                                                  provisioning

  Containers              Docker initially        Simple deployment and
                                                  packaging

  Kubernetes              Defer                   Not needed for the
                                                  initial scale
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 16. Key terminology to learn before implementation

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Three-tier architecture             Presentation, application and data
                                      separation

  Service boundary                    Contract separating independently
                                      operated components

  Stateless service                   Service does not rely on local
                                      memory for durable user state

  Horizontal scaling                  Adding more service instances

  Vertical scaling                    Increasing CPU/RAM of one machine

  Autoscaling                         Automatically adjusting instance
                                      count

  Concurrency                         Work handled at the same time

  Backpressure                        Preventing a downstream service
                                      from being overloaded

  Queue                               Buffer of work waiting for
                                      processing

  VPC                                 Isolated virtual cloud network

  Subnet                              IP range inside a network

  Ingress / egress                    Incoming / outgoing network traffic

  Private IP                          Internal network address

  IAM                                 Identity and access management

  TLS                                 Encryption for network
                                      communication

  CDN                                 Distributed cache for content
                                      delivery

  Object storage                      Storage for files and binary
                                      objects

  Connection pool                     Reusable bounded database
                                      connections

  RAG                                 Retrieval-augmented generation

  Embedding                           Vector representation of content

  Tenant                              A customer/business boundary in a
                                      multi-tenant platform

  P95 latency                         95% of measured requests complete
                                      at or below this duration

  RTO / RPO                           Recovery time / recovery point
                                      objectives

  SPOF                                Single point of failure
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. Architecture learning order

Study in this order before provisioning production infrastructure:

1.  **Application architecture:** frontend/backend separation, HTTP,
    REST, JSON, stateless services.
2.  **Cloud fundamentals:** regions, zones, VPC, subnet, routes,
    firewall, IAM.
3.  **Compute:** VMs, containers, Cloud Run, CPU/RAM, autoscaling.
4.  **Networking:** DNS, HTTPS, TLS, load balancers, private
    connectivity.
5.  **Databases:** PostgreSQL, indexes, transactions, connection pools,
    backups, pgvector.
6.  **Object storage:** buckets, object keys, signed URLs, lifecycle and
    retention.
7.  **Distributed systems:** queues, workers, retries, idempotency,
    backpressure.
8.  **AI serving:** inference runtimes, quantization, tokenization,
    batching, CPU scheduling.
9.  **Observability:** logs, metrics, traces, correlation IDs, SLOs.
10. **Reliability/security:** HA, backups, RTO/RPO, tenant isolation,
    IAM and secrets.

------------------------------------------------------------------------

## 18. Official documentation

Use these as the primary technical references:

-   [Cloud Run
    autoscaling](https://cloud.google.com/run/docs/about-instance-autoscaling)
-   [Cloud Run
    concurrency](https://cloud.google.com/run/docs/about-concurrency)
-   [Cloud Run Direct VPC
    egress](https://cloud.google.com/run/docs/configuring/vpc-direct-vpc)
-   [Cloud SQL for
    PostgreSQL](https://cloud.google.com/sql/docs/postgres)
-   [Cloud Storage signed
    URLs](https://cloud.google.com/storage/docs/access-control/signed-urls)
-   [Google Cloud VPC](https://cloud.google.com/vpc/docs/overview)
-   [Google Cloud IAM](https://cloud.google.com/iam/docs/overview)
-   [PostgreSQL documentation](https://www.postgresql.org/docs/)
-   [pgvector](https://github.com/pgvector/pgvector)
-   [OpenTelemetry](https://opentelemetry.io/docs/)
-   [SigNoz](https://signoz.io/docs/)
-   [OpenTofu](https://opentofu.org/docs/)

------------------------------------------------------------------------

## 19. Final architecture summary

The platform is intentionally divided into independently managed parts:

-   **Frontend:** static and globally cacheable.
-   **Backend:** stateless Rust API with managed horizontal scaling.
-   **Database:** managed PostgreSQL with pgvector.
-   **Media:** managed object storage.
-   **AI:** one fixed private CPU inference VM initially.
-   **Queue:** controls the rate of work sent to the AI server.
-   **Network:** private connectivity between application, data and AI
    resources.
-   **Observability:** traces and metrics across the complete request
    lifecycle.
-   **Infrastructure:** OpenTofu modules with separate application, data
    and AI lifecycles.

The central principle is:

> Scale the application according to customer traffic. Scale the
> database according to data and query demand. Scale the AI compute
> according to measured inference workload.

Do not confuse customer count with inference capacity. The AI VM is the
constrained processing resource, and the queue is the mechanism that
protects it.

**Implementation is deliberately outside the scope of this document.**
First understand the architecture, service responsibilities, network
boundaries, request lifecycles and failure modes. Then proceed to the
infrastructure design and deployment.
