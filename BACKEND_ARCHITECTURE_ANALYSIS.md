# OpenCTI Backend Architecture Analysis

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Entity Type Taxonomy](#2-entity-type-taxonomy)
3. [Data Model & Schema System](#3-data-model--schema-system)
4. [Storage Backends](#4-storage-backends)
5. [Relationship Model](#5-relationship-model)
6. [Module System](#6-module-system)
7. [Manager Layer](#7-manager-layer)
8. [Authentication & Authorization](#8-authentication--authorization)
9. [Connector & Ingestion Architecture](#9-connector--ingestion-architecture)
10. [Real-Time & Event System](#10-real-time--event-system)

---

## 1. Architecture Overview

OpenCTI's backend (`opencti-platform/opencti-graphql/`) is a layered Node.js/TypeScript application built on the STIX 2.1 standard. The platform exposes a GraphQL API via Apollo Server on top of Express.js.

### Layered Architecture

```
┌──────────────────────────────────────────────────────────┐
│          GraphQL API  (Apollo Server + Express)          │
│      HTTP/HTTPS  •  SSE  •  TAXII  •  Rolling Feeds     │
├──────────────────────────────────────────────────────────┤
│            Resolvers  (request / response mapping)       │
├──────────────────────────────────────────────────────────┤
│       Domain Layer  (business logic per entity type)     │
├──────────────────────────────────────────────────────────┤
│       Managers  (caching, rules, tasks, notifications)   │
├──────────────────────────────────────────────────────────┤
│       Module System  (entity definitions & converters)   │
├──────────────────────────────────────────────────────────┤
│       Database Middleware  (CRUD + access control)       │
├──────────────────────────────────────────────────────────┤
│  Storage Backends                                        │
│  Elasticsearch/OpenSearch • Redis • RabbitMQ • MinIO/S3  │
├──────────────────────────────────────────────────────────┤
│  External Systems  (Connectors • Auth Providers • TAXII) │
└──────────────────────────────────────────────────────────┘
```

### Key Entry Points

| File | Purpose |
|------|---------|
| `src/back.js` | Main entry — initializes telemetry, imports modules/managers, calls `platformStart()` |
| `src/boot.js` | Orchestrates platform lifecycle (start/stop) |
| `src/initialization.js` | Dependency checks (ES, MinIO, RabbitMQ, Redis, SMTP, Python) |
| `src/config/conf.js` | Central configuration for all subsystems |

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `src/schema/` | Entity type hierarchy, attributes, relationships, validators |
| `src/modules/` | 67+ self-contained domain modules |
| `src/domain/` | Business logic per entity/concept |
| `src/resolvers/` | GraphQL resolver bridge layer |
| `src/database/` | Storage engine adapters and middleware |
| `src/manager/` | 27 system-wide operational managers |
| `src/http/` | HTTP server, auth middleware, SSE |
| `src/graphql/` | Apollo Server setup, plugins, auth directives |

---

## 2. Entity Type Taxonomy

OpenCTI manages **200+ entity and relationship types**, organized into a strict hierarchy.

### 2.1 Abstract (Parent) Types

These are classification nodes in the type hierarchy — never instantiated directly:

| Constant | Value | Purpose |
|----------|-------|---------|
| `ABSTRACT_BASIC_OBJECT` | `Basic-Object` | Root of all objects |
| `ABSTRACT_STIX_OBJECT` | `Stix-Object` | All STIX-compliant objects |
| `ABSTRACT_STIX_CORE_OBJECT` | `Stix-Core-Object` | SDOs + SCOs |
| `ABSTRACT_STIX_DOMAIN_OBJECT` | `Stix-Domain-Object` | All SDOs |
| `ABSTRACT_STIX_CYBER_OBSERVABLE` | `Stix-Cyber-Observable` | All SCOs |
| `ABSTRACT_STIX_META_OBJECT` | `Stix-Meta-Object` | Labels, markings, etc. |
| `ABSTRACT_INTERNAL_OBJECT` | `Internal-Object` | Platform-internal entities |
| `ENTITY_TYPE_CONTAINER` | `Container` | All container SDOs |
| `ENTITY_TYPE_IDENTITY` | `Identity` | All identity subtypes |
| `ENTITY_TYPE_LOCATION` | `Location` | All location subtypes |
| `ENTITY_TYPE_THREAT_ACTOR` | `Threat-Actor` | All threat actor subtypes |

### 2.2 STIX Domain Objects (SDOs) — 28+ Types

#### Core SDOs

| Constant | Value |
|----------|-------|
| `ENTITY_TYPE_ATTACK_PATTERN` | `Attack-Pattern` |
| `ENTITY_TYPE_CAMPAIGN` | `Campaign` |
| `ENTITY_TYPE_COURSE_OF_ACTION` | `Course-Of-Action` |
| `ENTITY_TYPE_INFRASTRUCTURE` | `Infrastructure` |
| `ENTITY_TYPE_INTRUSION_SET` | `Intrusion-Set` |
| `ENTITY_TYPE_MALWARE` | `Malware` |
| `ENTITY_TYPE_TOOL` | `Tool` |
| `ENTITY_TYPE_VULNERABILITY` | `Vulnerability` |
| `ENTITY_TYPE_INCIDENT` | `Incident` |
| `ENTITY_TYPE_INDICATOR` | `Indicator` |
| `ENTITY_TYPE_MALWARE_ANALYSIS` | `Malware-Analysis` |
| `ENTITY_TYPE_DATA_COMPONENT` | `Data-Component` |
| `ENTITY_TYPE_DATA_SOURCE` | `Data-Source` |
| `ENTITY_TYPE_SECURITY_COVERAGE` | `Security-Coverage` |
| `ENTITY_TYPE_EVENT` | `Event` |
| `ENTITY_TYPE_NARRATIVE` | `Narrative` |
| `ENTITY_TYPE_CHANNEL` | `Channel` |
| `ENTITY_TYPE_LANGUAGE` | `Language` |

#### Container SDOs

| Constant | Value |
|----------|-------|
| `ENTITY_TYPE_CONTAINER_REPORT` | `Report` |
| `ENTITY_TYPE_CONTAINER_NOTE` | `Note` |
| `ENTITY_TYPE_CONTAINER_OPINION` | `Opinion` |
| `ENTITY_TYPE_CONTAINER_OBSERVED_DATA` | `Observed-Data` |
| `ENTITY_TYPE_CONTAINER_GROUPING` | `Grouping` |
| `ENTITY_TYPE_CONTAINER_FEEDBACK` | `Feedback` |
| `ENTITY_TYPE_CONTAINER_TASK` | `Task` |
| `ENTITY_TYPE_CONTAINER_CASE_INCIDENT` | `Case-Incident` |
| `ENTITY_TYPE_CONTAINER_CASE_RFI` | `Case-Rfi` |
| `ENTITY_TYPE_CONTAINER_CASE_RFT` | `Case-Rft` |

#### Identity SDOs

| Constant | Value |
|----------|-------|
| `ENTITY_TYPE_IDENTITY_INDIVIDUAL` | `Individual` |
| `ENTITY_TYPE_IDENTITY_ORGANIZATION` | `Organization` |
| `ENTITY_TYPE_IDENTITY_SECTOR` | `Sector` |
| `ENTITY_TYPE_IDENTITY_SYSTEM` | `System` |
| `ENTITY_TYPE_IDENTITY_SECURITY_PLATFORM` | `SecurityPlatform` |

#### Location SDOs

| Constant | Value |
|----------|-------|
| `ENTITY_TYPE_LOCATION_CITY` | `City` |
| `ENTITY_TYPE_LOCATION_COUNTRY` | `Country` |
| `ENTITY_TYPE_LOCATION_REGION` | `Region` |
| `ENTITY_TYPE_LOCATION_POSITION` | `Position` |
| `ENTITY_TYPE_LOCATION_ADMINISTRATIVE_AREA` | `Administrative-Area` |

#### Threat Actor SDOs

| Constant | Value |
|----------|-------|
| `ENTITY_TYPE_THREAT_ACTOR_GROUP` | `Threat-Actor-Group` |
| `ENTITY_TYPE_THREAT_ACTOR_INDIVIDUAL` | `Threat-Actor-Individual` |

### 2.3 STIX Cyber Observables (SCOs) — 31 Types

#### Standard Observables

| Constant | Value |
|----------|-------|
| `ENTITY_AUTONOMOUS_SYSTEM` | `Autonomous-System` |
| `ENTITY_DIRECTORY` | `Directory` |
| `ENTITY_DOMAIN_NAME` | `Domain-Name` |
| `ENTITY_EMAIL_ADDR` | `Email-Addr` |
| `ENTITY_EMAIL_MESSAGE` | `Email-Message` |
| `ENTITY_EMAIL_MIME_PART_TYPE` | `Email-Mime-Part-Type` |
| `ENTITY_IPV4_ADDR` | `IPv4-Addr` |
| `ENTITY_IPV6_ADDR` | `IPv6-Addr` |
| `ENTITY_MAC_ADDR` | `Mac-Addr` |
| `ENTITY_MUTEX` | `Mutex` |
| `ENTITY_NETWORK_TRAFFIC` | `Network-Traffic` |
| `ENTITY_PROCESS` | `Process` |
| `ENTITY_SOFTWARE` | `Software` |
| `ENTITY_URL` | `Url` |
| `ENTITY_USER_ACCOUNT` | `User-Account` |
| `ENTITY_WINDOWS_REGISTRY_KEY` | `Windows-Registry-Key` |
| `ENTITY_WINDOWS_REGISTRY_VALUE_TYPE` | `Windows-Registry-Value-Type` |

#### Hashed Observables

| Constant | Value |
|----------|-------|
| `ENTITY_HASHED_OBSERVABLE_ARTIFACT` | `Artifact` |
| `ENTITY_HASHED_OBSERVABLE_STIX_FILE` | `StixFile` |
| `ENTITY_HASHED_OBSERVABLE_X509_CERTIFICATE` | `X509-Certificate` |

#### OpenCTI Custom Observables

| Constant | Value |
|----------|-------|
| `ENTITY_CRYPTOGRAPHIC_KEY` | `Cryptographic-Key` |
| `ENTITY_CRYPTOGRAPHIC_WALLET` | `Cryptocurrency-Wallet` |
| `ENTITY_HOSTNAME` | `Hostname` |
| `ENTITY_TEXT` | `Text` |
| `ENTITY_CREDENTIAL` | `Credential` |
| `ENTITY_USER_AGENT` | `User-Agent` |
| `ENTITY_BANK_ACCOUNT` | `Bank-Account` |
| `ENTITY_TRACKING_NUMBER` | `Tracking-Number` |
| `ENTITY_PHONE_NUMBER` | `Phone-Number` |
| `ENTITY_PAYMENT_CARD` | `Payment-Card` |
| `ENTITY_MEDIA_CONTENT` | `Media-Content` |
| `ENTITY_PERSONA` | `Persona` |
| `ENTITY_SSH_KEY` | `SSH-Key` |
| `ENTITY_AI_PROMPT` | `AI-Prompt` |

### 2.4 STIX Meta Objects — 4 Types

| Constant | Value |
|----------|-------|
| `ENTITY_TYPE_LABEL` | `Label` |
| `ENTITY_TYPE_EXTERNAL_REFERENCE` | `External-Reference` |
| `ENTITY_TYPE_KILL_CHAIN_PHASE` | `Kill-Chain-Phase` |
| `ENTITY_TYPE_MARKING_DEFINITION` | `Marking-Definition` |

### 2.5 Internal (Platform) Objects — 27+ Types

| Constant | Value | Purpose |
|----------|-------|---------|
| `ENTITY_TYPE_SETTINGS` | `Settings` | Platform configuration |
| `ENTITY_TYPE_USER` | `User` | Platform users |
| `ENTITY_TYPE_GROUP` | `Group` | User groups |
| `ENTITY_TYPE_ROLE` | `Role` | Authorization roles |
| `ENTITY_TYPE_CAPABILITY` | `Capability` | Granular permissions |
| `ENTITY_TYPE_CONNECTOR` | `Connector` | External data connectors |
| `ENTITY_TYPE_WORK` | `work` | Processing jobs |
| `ENTITY_TYPE_BACKGROUND_TASK` | `BackgroundTask` | Async tasks |
| `ENTITY_TYPE_HISTORY` | `History` | Entity change history |
| `ENTITY_TYPE_ACTIVITY` | `Activity` | User activity audit |
| `ENTITY_TYPE_RULE` | `Rule` | Inference rules |
| `ENTITY_TYPE_RETENTION_RULE` | `RetentionRule` | Data retention policies |
| `ENTITY_TYPE_SYNC` | `Sync` | Data sync configurations |
| `ENTITY_TYPE_TAXII_COLLECTION` | `TaxiiCollection` | TAXII API collections |
| `ENTITY_TYPE_FEED` | `Feed` | Data feeds |
| `ENTITY_TYPE_STREAM_COLLECTION` | `StreamCollection` | Live stream collections |
| `ENTITY_TYPE_INTERNAL_FILE` | `InternalFile` | File metadata |
| `ENTITY_TYPE_STATUS_TEMPLATE` | `StatusTemplate` | Workflow statuses |
| `ENTITY_TYPE_STATUS` | `Status` | Workflow state |
| `ENTITY_TYPE_MIGRATION_STATUS` | `MigrationStatus` | Schema migrations |
| `ENTITY_TYPE_THEME` | `Theme` | UI themes |

### 2.6 Module-Specific Entity Types — 25+ Types

| Constant | Value | Purpose |
|----------|-------|---------|
| `ENTITY_TYPE_WORKSPACE` | `Workspace` | Investigations/dashboards |
| `ENTITY_TYPE_PUBLIC_DASHBOARD` | `PublicDashboard` | Shared dashboards |
| `ENTITY_TYPE_DELETE_OPERATION` | `DeleteOperation` | Deletion tracking |
| `ENTITY_TYPE_DRAFT_WORKSPACE` | `DraftWorkspace` | Draft content isolation |
| `ENTITY_TYPE_EXCLUSION_LIST` | `ExclusionList` | IOC exclusion management |
| `ENTITY_TYPE_SAVED_FILTER` | `SavedFilter` | Saved search filters |
| `ENTITY_TYPE_PIR` | `Pir` | Priority Intelligence Requirements |
| `ENTITY_TYPE_FINTEL_TEMPLATE` | `FintelTemplate` | Finished intelligence templates |
| `ENTITY_TYPE_FINTEL_DESIGN` | `FintelDesign` | Intelligence report designs |
| `ENTITY_TYPE_EMAIL_TEMPLATE` | `EmailTemplate` | Email notification templates |
| `ENTITY_TYPE_FORM` | `Form` | Dynamic form definitions |
| `ENTITY_TYPE_PLAYBOOK` | `Playbook` | Automation playbooks |
| `ENTITY_TYPE_DECAY_RULE` | `DecayRule` | Indicator decay scoring |
| `ENTITY_TYPE_DISSEMINATION_LIST` | `DisseminationList` | Distribution lists |
| `ENTITY_TYPE_ENTITY_SETTING` | `EntitySetting` | Per-type settings |
| `ENTITY_TYPE_VOCABULARY` | `Vocabulary` | Controlled vocabularies |
| `ENTITY_TYPE_NOTIFICATION` | `Notification` | User notifications |
| `ENTITY_TYPE_NOTIFIER` | `Notifier` | Notification channels |
| `ENTITY_TYPE_TRIGGER` | `Trigger` | Event triggers |
| `ENTITY_TYPE_MANAGER_CONFIGURATION` | `ManagerConfiguration` | Manager settings |
| `ENTITY_TYPE_INGESTION_RSS` | `IngestionRss` | RSS feed ingestion |
| `ENTITY_TYPE_INGESTION_TAXII` | `IngestionTaxii` | TAXII feed ingestion |
| `ENTITY_TYPE_INGESTION_CSV` | `IngestionCsv` | CSV file ingestion |
| `ENTITY_TYPE_INGESTION_JSON` | `IngestionJson` | JSON feed ingestion |
| `ENTITY_TYPE_AUTHENTICATION_PROVIDER` | `AuthenticationProvider` | Auth provider config |

---

## 3. Data Model & Schema System

### 3.1 Schema Registration Architecture

Every entity type is registered via the `registerDefinition()` function in `src/schema/module.ts`. The `ModuleDefinition<T, Z>` interface specifies:

```typescript
interface ModuleDefinition<T, Z> {
  type: {
    id: string;           // Module identifier
    name: string;         // Entity type name
    category: string;     // Parent abstract type
    aliased: boolean;     // Supports aliases
  };
  identifier: {           // How to generate deterministic IDs
    definition: Record<string, Array<{ src: string }>>;
    resolvers: Record<string, Function>;
  };
  attributes: AttributeDefinition[];   // Entity fields
  relations: RelationDefinition[];     // Allowed core relationships
  relationsRefs: RefRelationDef[];     // Reference relationships
  validators: {                         // Business rule validators
    validatorCreation?: Function;
    validatorUpdate?: Function;
  };
  representative: Function;            // Display representation
  converter_2_1: Function;             // STIX 2.1 converter
  overviewLayoutCustomization: Layout;  // UI layout config
}
```

### 3.2 Attribute Type System

Attributes are defined in `src/schema/attribute-definition.ts` and registered per entity type via `schemaAttributesDefinition.registerAttributes()`.

**Supported Attribute Types:**

| Type | Formats | Description |
|------|---------|-------------|
| `string` | `id`, `short`, `text`, `enum`, `vocabulary`, `json` | Text values with format constraints |
| `date` | — | ISO 8601 date/time |
| `boolean` | — | True/false |
| `numeric` | `integer`, `long`, `float` | Numeric values |
| `object` | `flat`, `standard`, `nested` | Embedded objects |
| `ref` | — | References to other entities |

**Attribute Properties:**

```typescript
interface BasicDefinition {
  name: string;              // Database field name
  label: string;             // UI display label
  type: AttrType;            // One of the types above
  multiple: boolean;         // Array or scalar
  mandatoryType: 'internal' | 'external' | 'customizable' | 'no';
  upsert: boolean;           // Mergeable on import
  isFilterable: boolean;     // Available in search filters
  editDefault: boolean;      // Has default edit behavior
  update?: boolean;          // Updatable after creation
  featureFlag?: string;      // Conditionally enabled
  requiredCapabilities?: string[];  // Permission-gated
}
```

### 3.3 Identifier Generation

Defined in `src/schema/identifier.js`, OpenCTI uses **contribution-based deterministic identifiers**:

- UUIDv5 generated from a combination of entity type + contributing fields
- Namespace: `OPENCTI_NAMESPACE`
- Example: A `Software` entity's ID is derived from `name + vendor + version`
- Ensures deduplication: identical entities always produce the same ID
- Custom resolvers handle complex contribution patterns

### 3.4 Core Entity Fields

Every entity stored in Elasticsearch includes:

| Field | Description |
|-------|-------------|
| `internal_id` | UUID primary key |
| `standard_id` | STIX-compliant identifier |
| `entity_type` | Concrete type (e.g., `Malware`) |
| `parent_types` | Type hierarchy array (e.g., `['Stix-Domain-Object', 'Stix-Core-Object', ...]`) |
| `created` | STIX creation timestamp |
| `modified` | STIX modification timestamp |
| `created_at` | Platform creation time |
| `updated_at` | Platform update time |
| `creator_id` | Creating user reference |
| `x_opencti_stix_ids` | Additional STIX IDs for merged entities |
| `confidence` | Confidence level (0-100) |
| `revoked` | Whether entity is revoked |
| `lang` | Language code |

---

## 4. Storage Backends

OpenCTI uses **four primary storage systems**, each serving a distinct purpose:

### 4.1 Elasticsearch / OpenSearch — Primary Data Store

**Driver:** `src/database/engine.ts` (192KB, the largest single file)

**Purpose:** Stores all entities, relationships, and provides full-text search.

**Index Strategy:**

| Index Category | Contents |
|----------------|----------|
| `opencti_internal_objects` | Settings, users, roles, capabilities, connectors |
| `opencti_stix_domain_objects` | SDOs (campaigns, malware, indicators, etc.) |
| `opencti_stix_cyber_observables` | SCOs (IPs, domains, files, etc.) |
| `opencti_stix_core_relationships` | Core STIX relationships |
| `opencti_stix_sighting_relationships` | Sighting relationships |
| `opencti_stix_ref_relationships` | Reference relationships |
| `opencti_stix_meta_objects` | Labels, markings, kill chain phases |
| `opencti_internal_relationships` | Platform-internal relationships |
| `opencti_inferred_entities` | Rule-engine generated entities |
| `opencti_inferred_relationships` | Rule-engine generated relationships |
| `opencti_draft_objects` | Draft workspace content (isolated) |
| `opencti_deleted_objects` | Soft-deleted entities |

**Key Capabilities:**
- Multi-shard rolling indices for horizontal scaling
- Aggregation pipelines for dashboards and analytics
- Full-text search with customizable analyzers
- Nested object queries for complex filtering
- Bulk indexing for high-throughput ingestion
- Index lifecycle management

**Access Patterns:**
- `elIndex()` — Index a single document
- `elBulk()` — Bulk index/update/delete
- `elPaginate()` — Paginated search queries
- `elRawSearch()` — Direct Elasticsearch queries
- `elAggregation*()` — Aggregation queries for widgets
- `elFindByIds()` — Batch ID lookups (DataLoader pattern)

### 4.2 Redis — Caching, Sessions, Locking, Streams

**Driver:** `src/database/redis.ts` (32KB)

**Purpose:** Multi-function in-memory data store.

**Usage Patterns:**

| Function | Description |
|----------|-------------|
| **Entity Caching** | Hot entity cache keyed by `internal_id`; invalidated on write |
| **Session Store** | User authentication sessions via `express-session` |
| **Distributed Locking** | `redlock` for cross-instance coordination (migrations, tasks) |
| **Event Streams** | Redis Streams for real-time event publishing |
| **Rate Limiting** | API rate limit counters |
| **Metrics** | Counters for telemetry and health monitoring |
| **Exclusion Lists** | In-memory IOC exclusion list cache |

**Stream Events:**
- `stream-live` — Live entity CRUD events for SSE consumers
- `stream-worker` — Work queue events for connectors
- Stream groups for consumer coordination

### 4.3 RabbitMQ — Message Queuing & Connector Communication

**Driver:** `src/database/rabbitmq.js` (29KB)

**Purpose:** Asynchronous job processing and connector communication.

**Queue Architecture:**

| Queue Type | Purpose |
|------------|---------|
| `push_exchange` | Fan-out exchange for connector work distribution |
| Per-connector queues | Dedicated queues per registered connector |
| Worker queues | Background task processing |
| Ingestion queues | External data feed processing |

**Key Operations:**
- `pushToWorkerForConnector()` — Send work bundles to specific connectors
- `rabbitMQListenExchange()` — Listen for connector responses
- `registerConnectorQueues()` — Create/bind queues when connectors register
- Message acknowledgment and retry handling
- Dead letter queue support

### 4.4 MinIO / S3 — File & Object Storage

**Driver:** `src/database/file-storage.ts` (36KB) + `src/database/raw-file-storage.ts` (7KB)

**Purpose:** Stores binary files, exports, imports, and document attachments.

**Bucket Structure:**

| Path Pattern | Contents |
|--------------|----------|
| `import/` | STIX bundle imports |
| `export/` | Generated exports (CSV, STIX, PDF) |
| `global/` | Platform-wide files |
| `data/{entity_type}/{entity_id}/` | Entity-specific file attachments |
| `support/` | Support packages |

**Key Features:**
- File versioning with metadata tracking
- MIME type detection and validation
- Streaming upload/download support
- File content indexing integration (via `fileIndexManager`)
- Presigned URL generation for direct client access
- Automatic cleanup on entity deletion

---

## 5. Relationship Model

### 5.1 Relationship Categories

OpenCTI supports **four categories** of relationships, each stored differently:

#### STIX Core Relationships (~50 types)

Standard STIX 2.1 relationships stored as first-class entities in Elasticsearch with their own `internal_id`, attributes, confidence, and metadata.

**Standard STIX Relations:**
`delivers`, `targets`, `uses`, `attributed-to`, `compromises`, `originates-from`, `investigates`, `mitigates`, `located-at`, `indicates`, `based-on`, `communicates-with`, `consists-of`, `controls`, `has`, `hosts`, `owns`, `authored-by`, `beacons-to`, `exfiltrates-to`, `downloads`, `drops`, `exploits`, `variant-of`, `characterizes`, `analysis-of`, `impersonates`, `remediates`, `related-to`, `derived-from`, `duplicate-of`, `belongs-to`, `resolves-to`

**OpenCTI Extended Relations:**
`part-of`, `cooperates-with`, `participates-in`, `publishes`, `amplifies`, `subnarrative-of`, `employed-by`, `resides-in`, `citizen-of`, `national-of`, `known-as`, `reports-to`, `supports`, `should-cover`, `has-covered`

**MITRE Relations:**
`subtechnique-of`, `revoked-by`, `detects`

#### Sighting Relationships

Special STIX relationship type: `stix-sighting-relationship` — represents an observation of an indicator in a specific context.

#### Reference Relationships (~30 types)

Lightweight relationships for metadata association (labels, markings, external references) and observable linkage (email sender, DNS resolution, parent directory, etc.). Stored as edges rather than full entities.

**Meta References:** `created-by`, `object-marking`, `object-label`, `object`, `external-reference`, `kill-chain-phase`, `object-assignee`, `object-participant`

**Observable References:** `operating-system`, `sample`, `contains`, `resolves-to`, `belongs-to`, `from`, `sender`, `to`, `cc`, `bcc`, `parent-directory`, `src`, `dst`, `image`, `parent`, `child`, `values`, `service-dll`

#### Internal Relationships (~9 types)

Platform-only relationships for access control and organizational structure:
`migrates`, `member-of`, `participate-to`, `allowed-by`, `has-role`, `has-capability`, `has-capability-in-draft`, `accesses-to`, `in-pir`

### 5.2 Relationship Mapping Enforcement

Allowed source-target combinations are defined in `src/database/stix.ts` via `stixCoreRelationshipsMapping`:

```typescript
// Example: Attack-Pattern can target Identity, Location, Vulnerability
stixCoreRelationshipsMapping[`Attack-Pattern_Identity`] = [
  { name: 'targets', type: 'stix-core' }
];
```

This enforces STIX compliance and prevents invalid relationship creation.

---

## 6. Module System

### 6.1 Module Structure

Each of the 67+ modules in `src/modules/` follows a consistent pattern:

```
modules/{entity-name}/
├── {entity-name}.ts              # ModuleDefinition + registerDefinition()
├── {entity-name}.graphql         # GraphQL type/query/mutation definitions
├── {entity-name}-resolver.ts     # GraphQL resolver implementations
├── {entity-name}-domain.ts       # Business logic (create, update, delete)
├── {entity-name}-types.ts        # TypeScript interfaces
└── {entity-name}-converter.ts    # STIX 2.1 format conversion
```

### 6.2 Module Categories

**STIX Domain Objects:** `attackPattern/`, `campaign/`, `courseOfAction/`, `incident/`, `intrusionSet/`, `malware/`, `threatActorGroup/`, `threatActorIndividual/`, `tool/`, `vulnerability/`, `indicator/`, `malwareAnalysis/`, `narrative/`, `channel/`, `event/`, `language/`, `dataComponent/`, `dataSource/`, `securityCoverage/`

**Containers:** `report/`, `grouping/`, `note/`, `opinion/`, `observedData/`, `case/` (with sub-modules: `case-incident/`, `case-rfi/`, `case-rft/`, `feedback/`), `task/`

**Identities:** `individual/`, `organization/`, `sector/`, `system/`, `securityPlatform/`

**Locations:** `city/`, `country/`, `region/`, `position/`, `administrativeArea/`

**Infrastructure/Config:** `ingestion/` (RSS, TAXII, CSV, JSON), `auth/`, `authenticationProvider/`, `entitySetting/`, `managerConfiguration/`, `vocabulary/`, `workflow/`

**Enterprise Features:** `workspace/`, `publicDashboard/`, `playbook/`, `fintelTemplate/`, `fintelDesign/`, `emailTemplate/`, `form/`, `disseminationList/`, `exclusionList/`, `decayRule/`, `notification/`, `notifier/`, `trigger/`, `pir/`

**Internal:** `deleteOperation/`, `draftWorkspace/`, `savedFilter/`, `support/`, `ai/`, `xtm/hub/`, `metrics/`, `catalog/`

### 6.3 Registration Flow

In `src/modules/index.ts`:
1. **Attribute registration** — Base attributes for standard types
2. **Reference registration** — Reference relationship definitions
3. **Module registration** — Each module calls `registerDefinition()` to register its types, attributes, relationships, and converters
4. **GraphQL registration** — Schema and resolvers are composed into the API

---

## 7. Manager Layer

The 27 managers in `src/manager/` handle cross-cutting system concerns:

| Manager | File | Purpose |
|---------|------|---------|
| **Cache** | `cacheManager.ts` | Redis-backed entity and settings caching |
| **Activity** | `activityManager.ts` | User activity audit trail |
| **Ingestion** | `ingestionManager.ts` | RSS, TAXII, CSV, JSON feed processing |
| **Connector** | `connectorManager.js` | External connector lifecycle management |
| **Task** | `taskManager.js` | Background task scheduling and execution |
| **Rule** | `ruleManager.ts` | Inference engine (forward chaining) |
| **Sync** | `syncManager.js` | Data synchronization with remote instances |
| **Notification** | `notificationManager.ts` | User notification delivery |
| **Publisher** | `publisherManager.ts` | Event publishing to external systems |
| **History** | `historyManager.ts` | Entity change tracking |
| **File Index** | `fileIndexManager.ts` | Document content indexing |
| **Playbook** | `playbookManager/` | Automation playbook execution |
| **Expired** | `expiredManager.js` | Expired entity cleanup |
| **GC** | `garbageCollectionManager.ts` | Resource cleanup |
| **Telemetry** | `telemetryManager.ts` | Metrics collection |
| **Cluster** | `clusterManager.ts` | Multi-instance coordination |
| **Exclusion List** | `exclusionListCacheBuildManager.ts` | IOC exclusion cache |
| **Retention** | `retentionManager.ts` | Data retention enforcement |
| **Indicator Decay** | `indicatorDecayManager.ts` | Indicator confidence decay |
| **PIR** | `pirManager.ts` | Priority Intelligence Requirements |
| **Hub Registration** | `hubRegistrationManager.ts` | Hub sync |

Each manager extends a common `managerModule.ts` abstraction with configurable scheduling (cron-based or event-driven).

---

## 8. Authentication & Authorization

### 8.1 Authentication Providers

Six supported providers in `src/modules/auth/`:

| Provider | File | Method |
|----------|------|--------|
| **Local** | `provider-local.ts` | Username/password |
| **LDAP** | `provider-ldap.ts` | LDAP/Active Directory |
| **OpenID Connect** | `provider-oidc.ts` | OAuth2/OIDC (Keycloak, Azure AD, etc.) |
| **SAML** | `provider-saml.ts` | SAML 2.0 (Okta, ADFS, etc.) |
| **Certificate** | `provider-cert.ts` | Client TLS certificate |
| **Headers** | `provider-headers.ts` | Reverse proxy header authentication |

### 8.2 Authorization Model

- **Role-Based Access Control (RBAC):** Users belong to Groups, which have Roles with Capabilities
- **Field-level auth:** `@auth` GraphQL directive gates field access
- **Capability checks:** Granular permissions (e.g., `KNOWLEDGE_KNUPDATE`, `SETTINGS_SETMARKINGS`)
- **Confidence levels:** Users have max confidence; entities beyond their level are read-only
- **Organization isolation:** Multi-tenancy via organization-scoped data access
- **Marking restrictions:** TLP/PAP marking-based visibility filtering
- **Draft isolation:** Draft workspaces provide content isolation per user

---

## 9. Connector & Ingestion Architecture

### 9.1 Connector Types

| Type | Direction | Purpose |
|------|-----------|---------|
| **Import (External)** | Inbound | Push STIX bundles from external tools |
| **Import (Built-in)** | Inbound | Platform-native enrichment |
| **Export** | Outbound | Generate exports (STIX, CSV, PDF) |
| **Stream** | Bidirectional | Real-time data streaming |

### 9.2 Ingestion Connectors

Built-in data ingestion from external feeds:

| Type | Feed Format | Manager |
|------|-------------|---------|
| `IngestionRss` | RSS/Atom feeds | `ingestionManager.ts` |
| `IngestionTaxii` | TAXII 2.0/2.1 | `ingestionManager.ts` |
| `IngestionCsv` | CSV files | `ingestionManager.ts` |
| `IngestionJson` | JSON/REST APIs | `ingestionManager.ts` |

### 9.3 Data Flow

```
External Source → Connector → RabbitMQ Queue → Worker Processing
    → STIX Conversion → Deduplication (identifier check)
    → Elasticsearch Indexing → Redis Cache Invalidation
    → Redis Stream Event → SSE Push to UI
```

---

## 10. Real-Time & Event System

### 10.1 Event Architecture

```
Entity Change (CRUD)
    ↓
Redis Stream (stream-live)
    ↓
┌────────────────────────────────────┐
│  SSE Middleware (Server-Sent Events) │ → Browser clients
│  History Manager                      │ → Change log
│  Activity Manager                     │ → Audit trail
│  Notification Manager                 │ → User alerts
│  Rule Manager                         │ → Inference engine
│  Playbook Manager                     │ → Automation
└────────────────────────────────────┘
```

### 10.2 Components

| Component | File | Purpose |
|-----------|------|---------|
| **SSE Middleware** | `src/graphql/sseMiddleware.js` | Push live updates to browser |
| **Redis Streams** | `src/database/redis-stream.ts` | Event bus for all entity changes |
| **Stream Consumer Registry** | `src/graphql/streamConsumerRegistry.ts` | Manages stream subscriptions |
| **User Action Listener** | `src/manager/activityListener.ts` | Captures all user actions |

### 10.3 GraphQL Security

The API layer includes extensive security hardening:
- **GraphQL Armor:** Query complexity limits, depth limits, alias limits
- **Batch protection:** `graphql-no-alias` prevents batch attacks
- **Field suggestion blocking:** Prevents schema enumeration
- **Introspection control:** Configurable schema introspection
- **Rate limiting:** Per-IP and per-user rate limits
- **HTTPS/cert auth:** TLS with optional client certificates

---

## Summary Statistics

| Category | Count |
|----------|-------|
| STIX Domain Objects (SDOs) | 28+ concrete types |
| STIX Cyber Observables (SCOs) | 31 types |
| STIX Meta Objects | 4 types |
| Internal Objects | 27+ types |
| Module-Specific Types | 25+ types |
| STIX Core Relationships | 50+ types |
| Reference Relationships | 30+ types |
| Internal Relationships | 9 types |
| Abstract/Parent Types | 12 types |
| **Total Entity/Relationship Types** | **~200+** |
| Domain Modules | 67+ |
| System Managers | 27 |
| Auth Providers | 6 |
| Storage Backends | 4 (Elasticsearch, Redis, RabbitMQ, MinIO) |
