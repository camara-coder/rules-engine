# Hierarchical Rules Engine - Comprehensive Design Document

## Document Information

**Document Title**: Hierarchical Rules Engine - System Design Specification
**Version**: 1.0
**Date**: October 2025
**Status**: Implementation Complete
**Classification**: Internal Technical Documentation

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Overview](#2-system-overview)
3. [Architecture Design](#3-architecture-design)
4. [Data Design](#4-data-design)
5. [Component Design](#5-component-design)
6. [Sequence Diagrams](#6-sequence-diagrams)
7. [API Design](#7-api-design)
8. [Security Architecture](#8-security-architecture)
9. [Performance Considerations](#9-performance-considerations)
10. [Deployment Architecture](#10-deployment-architecture)
11. [Future Enhancements](#11-future-enhancements)

---

## 1. Executive Summary

### 1.1 Purpose

The Hierarchical Rules Engine is a declarative configuration management system that enables organizations to define, manage, and evaluate business rules across complex multi-level entity hierarchies. The system eliminates hardcoded business logic, reduces deployment overhead, and empowers non-technical users to manage configurations through a rules-based approach.

### 1.2 Business Problem

Traditional configuration management approaches suffer from:
- **Hardcoded Logic**: Business rules embedded in application code requiring deployments for changes
- **Configuration Sprawl**: Thousands of configuration files with no clear inheritance model
- **Slow Response Time**: Weeks to adapt to regulatory changes or market conditions
- **High Risk**: Every configuration change requires code deployment and testing
- **Poor Auditability**: No clear trail of who changed what configuration and when
- **Scalability Issues**: Difficulty managing configurations across thousands of entities

### 1.3 Solution Overview

The Hierarchical Rules Engine provides:
- **Five-Level Entity Hierarchy**: Natural organizational modeling (Global → Region → Country → City → Customer)
- **Declarative Rules**: Business logic expressed as condition-action pairs with priorities
- **Dynamic Composition**: Runtime evaluation combining applicable rules based on hierarchy and conditions
- **Zero-Deployment Changes**: Configuration updates via API without code changes
- **Time-Based Activation**: Rules automatically activate/deactivate based on effective dates
- **Complete Audit Trail**: Immutable history of all configuration changes
- **RESTful API**: Programmatic access to all functionality

### 1.4 Key Benefits

| Stakeholder | Benefit |
|------------|---------|
| **Business Users** | Update configurations instantly without technical knowledge |
| **Developers** | Focus on features instead of configuration management |
| **Compliance Teams** | Rapid response to regulatory changes with full audit trail |
| **Operations** | Reduced incidents from deployments, better monitoring |
| **Executives** | Faster time-to-market, reduced operational costs |

---

## 2. System Overview

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │   Web UI (React) │         │  External Apps   │             │
│  │   - Entity Mgmt  │         │  - API Clients   │             │
│  │   - Rule Mgmt    │         │  - Integrations  │             │
│  │   - Preview Tool │         │  - Webhooks      │             │
│  └──────────────────┘         └──────────────────┘             │
│           │                            │                         │
│           └────────────┬───────────────┘                         │
│                        │ HTTPS/REST                              │
└────────────────────────┼───────────────────────────────────────┘
                         │
┌────────────────────────┼───────────────────────────────────────┐
│                        │       API LAYER                         │
├────────────────────────┼───────────────────────────────────────┤
│                        ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              HTTP Server (Gorilla Mux)                  │   │
│  │  - CORS Middleware                                      │   │
│  │  - Logging Middleware                                   │   │
│  │  - Authentication Middleware (Future)                   │   │
│  │  - Request ID Middleware                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                        │                                         │
│                        ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    HTTP Handlers                         │   │
│  │  - Entity Handlers (CRUD)                               │   │
│  │  - Rule Handlers (CRUD)                                 │   │
│  │  - Evaluation Handler                                   │   │
│  │  - Test Handler                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
└────────────────────────┼───────────────────────────────────────┘
                         │
┌────────────────────────┼───────────────────────────────────────┐
│                        │    SERVICE LAYER                        │
├────────────────────────┼───────────────────────────────────────┤
│                        ▼                                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │ Entity Service   │  │  Rule Service    │  │ Validation   │ │
│  │ - CRUD Ops       │  │  - CRUD Ops      │  │ Service      │ │
│  │ - Hierarchy Mgmt │  │  - Search        │  │ - Input Val  │ │
│  └──────────────────┘  └──────────────────┘  └──────────────┘ │
│           │                     │                     │          │
│  ┌────────┴─────────────────────┴─────────────────────┴──────┐ │
│  │              Evaluation Service                            │ │
│  │  - Configuration Composition                              │ │
│  │  - Rule Evaluation Orchestration                          │ │
│  └───────────────────────────────────────────────────────────┘ │
└────────────────────────┼───────────────────────────────────────┘
                         │
┌────────────────────────┼───────────────────────────────────────┐
│                        │   ALGORITHM LAYER                       │
├────────────────────────┼───────────────────────────────────────┤
│                        ▼                                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │ Hierarchy Walker │  │  Condition       │  │ Composition  │ │
│  │ - GetAncestors   │  │  Evaluator       │  │ Engine       │ │
│  │ - GetDescendants │  │  - 10 Operators  │  │ - Merging    │ │
│  │ - Validation     │  │  - Boolean Logic │  │ - Priority   │ │
│  └──────────────────┘  └──────────────────┘  └──────────────┘ │
└────────────────────────┼───────────────────────────────────────┘
                         │
┌────────────────────────┼───────────────────────────────────────┐
│                        │  REPOSITORY LAYER                       │
├────────────────────────┼───────────────────────────────────────┤
│                        ▼                                         │
│  ┌──────────────────┐          ┌──────────────────┐            │
│  │ Entity Repo      │          │  Rule Repo       │            │
│  │ - CRUD           │          │  - CRUD          │            │
│  │ - Query Filters  │          │  - Query Filters │            │
│  │ - Count          │          │  - Count         │            │
│  └──────────────────┘          └──────────────────┘            │
│           │                              │                       │
│           └──────────────┬───────────────┘                       │
│                          ▼                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Database Abstraction Layer                  │   │
│  │  - Connection Pool Management                           │   │
│  │  - Query Logging                                        │   │
│  │  - Transaction Management                               │   │
│  │  - Error Handling                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
└────────────────────────┼───────────────────────────────────────┘
                         │
┌────────────────────────┼───────────────────────────────────────┐
│                        │     DATA LAYER                          │
├────────────────────────┼───────────────────────────────────────┤
│                        ▼                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                PostgreSQL Database                       │   │
│  │                                                          │   │
│  │  Tables:                                                 │   │
│  │  - entities                                              │   │
│  │  - rules                                                 │   │
│  │  - audit_log (future)                                    │   │
│  │                                                          │   │
│  │  Indexes:                                                │   │
│  │  - entity_id (PK, UUID)                                  │   │
│  │  - parent_entity_id (FK, B-tree)                         │   │
│  │  - entity_code (Unique, B-tree)                          │   │
│  │  - hierarchy_level (B-tree)                              │   │
│  │  - rule_id (PK, UUID)                                    │   │
│  │  - rule_code (Unique, B-tree)                            │   │
│  │  - applies_to_level (B-tree)                             │   │
│  │  - status (B-tree)                                       │   │
│  │  - effective_from, effective_to (B-tree)                 │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Technology Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Frontend** | React 18 | Modern UI library with hooks, component reusability |
| **Frontend Routing** | React Router v6 | Client-side routing, declarative navigation |
| **HTTP Client** | Fetch API | Native browser API, modern async/await support |
| **Backend** | Go 1.21+ | High performance, strong typing, excellent concurrency |
| **HTTP Framework** | Gorilla Mux | Mature, flexible routing, middleware support |
| **Database** | PostgreSQL 14+ | ACID compliance, JSONB support, mature ecosystem |
| **Database Driver** | lib/pq | Standard PostgreSQL driver for Go |
| **UUID Generation** | google/uuid | RFC 4122 compliant UUID generation |
| **Deployment** | Docker + Docker Compose | Containerization for consistency, easy local development |

### 2.3 Design Principles

1. **Separation of Concerns**: Clear boundaries between layers (API, Service, Algorithm, Repository, Data)
2. **Single Responsibility**: Each component has one well-defined purpose
3. **Open/Closed Principle**: Open for extension via new rules, closed for modification
4. **Dependency Inversion**: High-level modules don't depend on low-level modules
5. **Interface Segregation**: Clients depend only on interfaces they use
6. **DRY (Don't Repeat Yourself)**: Shared logic in reusable components
7. **Declarative over Imperative**: Rules express "what" not "how"
8. **Immutable Audit Trail**: All changes are logged, never deleted
9. **Fail-Safe Defaults**: Conservative defaults that can be overridden
10. **Performance by Design**: Efficient queries, proper indexing, caching strategy

---

## 3. Architecture Design

### 3.1 Layered Architecture

#### 3.1.1 Client Layer

**Responsibility**: User interaction and presentation logic

**Components**:
- **Web UI (React)**
  - Entity management interface (tree view, CRUD forms)
  - Rule management interface (visual condition builder, JSON editor)
  - Configuration preview tool
  - Test harness for rules
  - Audit history viewer

- **External Applications**
  - API clients consuming the REST API
  - Third-party integrations
  - Webhook consumers
  - CLI tools

**Communication**: HTTPS REST API with JSON payloads

#### 3.1.2 API Layer

**Responsibility**: HTTP request/response handling, routing, middleware

**Components**:
- **HTTP Server**: Gorilla Mux router
- **Middleware Stack**:
  - CORS handler (cross-origin resource sharing)
  - Request logging (request ID, method, path, duration)
  - Authentication (future: JWT validation)
  - Authorization (future: role-based access control)
  - Rate limiting (future: prevent abuse)
  - Compression (future: gzip responses)

- **HTTP Handlers**:
  - Entity handlers (Create, Read, Update, Delete, List)
  - Rule handlers (Create, Read, Update, Delete, List, Search)
  - Evaluation handler (evaluate configuration for entity)
  - Test handler (test rule against entity attributes)
  - Health check handler

**Communication**: Calls service layer methods, returns HTTP responses

#### 3.1.3 Service Layer

**Responsibility**: Business logic orchestration, transaction management, validation

**Components**:
- **Entity Service**:
  - CRUD operations with validation
  - Hierarchy relationship management
  - Prevent circular references
  - Cascade operations (soft delete children)

- **Rule Service**:
  - CRUD operations with validation
  - Rule search and filtering
  - Effective date validation
  - Condition schema validation

- **Validation Service**:
  - Entity validation (required fields, hierarchy level constraints)
  - Rule validation (condition syntax, output schema)
  - Referential integrity checks

- **Evaluation Service**:
  - Configuration composition orchestrator
  - Calls hierarchy walker to get ancestor chain
  - Calls rule repository to get applicable rules
  - Calls condition evaluator for each rule
  - Calls composition engine to merge configurations
  - Returns final effective configuration

**Communication**: Calls algorithm layer and repository layer, returns domain objects

#### 3.1.4 Algorithm Layer

**Responsibility**: Core computational logic for hierarchy traversal, condition evaluation, configuration merging

**Components**:
- **Hierarchy Walker**:
  - GetAncestorChain: Walk up from entity to root
  - GetDescendants: Walk down from entity to leaves
  - ValidateHierarchy: Detect cycles, validate levels
  - CalculateDepth: Compute hierarchy depth

- **Condition Evaluator**:
  - 10 operators: equals, not_equals, in, not_in, gt, gte, lt, lte, exists, matches
  - Boolean logic: AND, OR, nested conditions
  - Field extraction from entity attributes
  - Type-aware comparison (string, number, boolean, array)
  - Regex pattern matching

- **Composition Engine**:
  - Priority-based merging algorithm
  - Deep merge of nested JSON objects
  - Conflict resolution (highest priority wins)
  - Resolution path tracking

**Communication**: Pure functions, no external dependencies, returns computed results

#### 3.1.5 Repository Layer

**Responsibility**: Data access abstraction, query construction, result mapping

**Components**:
- **Entity Repository**:
  - Create, Read, Update, Delete operations
  - List with filters (parent_id, status, hierarchy_level)
  - Count matching entities
  - GetChildren (direct children of an entity)

- **Rule Repository**:
  - Create, Read, Update, Delete operations
  - List with filters (applies_to_level, status, effective dates)
  - Count matching rules
  - GetActiveRulesForLevel (rules applicable to hierarchy level)

- **Database Abstraction**:
  - Connection pool management
  - Query logging (SQL, parameters, duration)
  - Transaction support
  - Prepared statement caching
  - Error translation (SQL errors to domain errors)

**Communication**: Executes SQL queries, returns domain models

#### 3.1.6 Data Layer

**Responsibility**: Persistent storage, ACID transactions, indexing

**Components**:
- **PostgreSQL Database**:
  - Tables: entities, rules, audit_log (future)
  - Constraints: Primary keys, foreign keys, unique constraints, check constraints
  - Indexes: B-tree indexes on frequently queried columns
  - JSONB: Flexible storage for attributes, conditions, output_config
  - Full-text search: GIN indexes on text fields (future)

**Communication**: SQL protocol, returns result sets

### 3.2 Data Flow Architecture

#### 3.2.1 Configuration Evaluation Flow

```
Client Request
    │
    ▼
[HTTP Handler: EvaluateConfiguration]
    │
    ├─ Parse entity_id from request body
    ├─ Validate entity_id format
    │
    ▼
[Evaluation Service: Compose]
    │
    ├─ Step 1: Get target entity
    │   └─ [Entity Repository: GetByID]
    │       └─ SQL: SELECT * FROM entities WHERE entity_id = ?
    │
    ├─ Step 2: Build ancestor chain
    │   └─ [Hierarchy Walker: GetAncestorChain]
    │       └─ Recursive SQL: Walk parent_entity_id upwards
    │       └─ Returns: [Global, Region, Country, City, Customer]
    │
    ├─ Step 3: For each hierarchy level (0 to 4)
    │   │
    │   ├─ Get active rules for this level
    │   │   └─ [Rule Repository: GetActiveRulesForLevel]
    │   │       └─ SQL: SELECT * FROM rules
    │   │            WHERE applies_to_level = ?
    │   │              AND status = 'active'
    │   │              AND (effective_from IS NULL OR effective_from <= NOW())
    │   │              AND (effective_to IS NULL OR effective_to > NOW())
    │   │            ORDER BY priority
    │   │
    │   └─ For each rule
    │       │
    │       ├─ Evaluate conditions against entity
    │       │   └─ [Condition Evaluator: Evaluate]
    │       │       ├─ Extract field value from entity attributes
    │       │       ├─ Apply operator (equals, in, gt, exists, etc.)
    │       │       ├─ Handle AND/OR logic for nested conditions
    │       │       └─ Returns: true/false
    │       │
    │       └─ If condition matches, add to applicable rules
    │
    ├─ Step 4: Sort applicable rules by priority (ascending)
    │
    ├─ Step 5: Merge configurations
    │   └─ [Composition Engine: Merge]
    │       ├─ Start with empty config
    │       ├─ For each rule (low to high priority)
    │       │   └─ Deep merge rule.output_config into result
    │       │       ├─ Primitive values: overwrite
    │       │       ├─ Arrays: replace entire array
    │       │       ├─ Objects: recursively merge
    │       │       └─ null: remove key
    │       └─ Returns: final effective configuration
    │
    └─ Step 6: Build response
        ├─ effective_config: merged configuration
        ├─ resolution_path: hierarchy chain with rule counts
        ├─ metadata: total rules evaluated/applied, timing
        └─ Returns JSON response
```

#### 3.2.2 Entity Creation Flow

```
Client Request
    │
    ▼
[HTTP Handler: CreateEntity]
    │
    ├─ Parse JSON request body
    ├─ Validate required fields
    │
    ▼
[Entity Service: Create]
    │
    ├─ Validate hierarchy level (0-4)
    ├─ Validate parent relationship
    │   ├─ If level = 0: parent must be nil
    │   ├─ If level > 0: parent must exist
    │   └─ Parent's level must be (level - 1)
    │
    ├─ Validate entity_code uniqueness
    │   └─ [Entity Repository: GetByCode]
    │       └─ Should return "not found"
    │
    ├─ Validate attributes JSON schema
    ├─ Validate tags format
    │
    ▼
[Entity Repository: Create]
    │
    ├─ Generate UUID if not provided
    ├─ Set timestamps (created_at, updated_at)
    ├─ Execute INSERT query
    │   └─ SQL: INSERT INTO entities (...)
    │       VALUES (?, ?, ...)
    │
    └─ Return created entity
        │
        ▼
[HTTP Handler: CreateEntity]
    │
    └─ Return 201 Created with entity JSON
```

#### 3.2.3 Rule Creation Flow

```
Client Request
    │
    ▼
[HTTP Handler: CreateRule]
    │
    ├─ Parse JSON request body
    ├─ Validate required fields
    │
    ▼
[Rule Service: Create]
    │
    ├─ Validate applies_to_level (0-4)
    ├─ Validate priority (integer > 0)
    ├─ Validate conditions JSON
    │   ├─ Check operator is valid
    │   ├─ Check field path syntax
    │   └─ Validate nested AND/OR structure
    │
    ├─ Validate output_config JSON
    │   └─ Must be valid JSON object
    │
    ├─ Validate effective dates
    │   └─ effective_from < effective_to (if both set)
    │
    ├─ Validate rule_code uniqueness
    │   └─ [Rule Repository: GetByCode]
    │       └─ Should return "not found"
    │
    ▼
[Rule Repository: Create]
    │
    ├─ Generate UUID if not provided
    ├─ Set timestamps (created_at, updated_at)
    ├─ Execute INSERT query
    │   └─ SQL: INSERT INTO rules (...)
    │       VALUES (?, ?, ...)
    │
    └─ Return created rule
        │
        ▼
[HTTP Handler: CreateRule]
    │
    └─ Return 201 Created with rule JSON
```

---

## 4. Data Design

### 4.1 Entity-Relationship Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         ENTITIES                             │
├─────────────────────────────────────────────────────────────┤
│ PK  entity_id              UUID                              │
│ FK  parent_entity_id       UUID (nullable)                   │
│     hierarchy_level        INTEGER (0-4)                     │
│ UK  entity_code            VARCHAR(100)                      │
│     display_name           VARCHAR(255)                      │
│     description            TEXT (nullable)                   │
│     attributes             JSONB                             │
│     tags                   TEXT[]                            │
│     status                 VARCHAR(20) DEFAULT 'active'      │
│     created_at             TIMESTAMP                         │
│     updated_at             TIMESTAMP                         │
│     created_by             VARCHAR(100)                      │
│     updated_by             VARCHAR(100)                      │
├─────────────────────────────────────────────────────────────┤
│ Indexes:                                                     │
│  - PRIMARY KEY (entity_id)                                   │
│  - FOREIGN KEY (parent_entity_id) REFERENCES entities        │
│  - UNIQUE (entity_code)                                      │
│  - INDEX (parent_entity_id)                                  │
│  - INDEX (hierarchy_level)                                   │
│  - INDEX (status)                                            │
│  - INDEX (entity_code) (for fast lookups)                    │
├─────────────────────────────────────────────────────────────┤
│ Constraints:                                                 │
│  - CHECK (hierarchy_level >= 0 AND hierarchy_level <= 4)    │
│  - CHECK (status IN ('active', 'inactive', 'deleted'))      │
│  - CHECK (level 0 has no parent, level > 0 has parent)      │
└─────────────────────────────────────────────────────────────┘
                        │
                        │ parent_entity_id
                        │ (self-referential FK)
                        │
                        ▼
                ┌───────────────┐
                │   Hierarchy   │
                │    Global     │ Level 0
                │      │        │
                │   Regions     │ Level 1
                │      │        │
                │  Countries    │ Level 2
                │      │        │
                │    Cities     │ Level 3
                │      │        │
                │  Customers    │ Level 4
                └───────────────┘


┌─────────────────────────────────────────────────────────────┐
│                          RULES                               │
├─────────────────────────────────────────────────────────────┤
│ PK  rule_id                UUID                              │
│ UK  rule_code              VARCHAR(100)                      │
│     rule_name              VARCHAR(255)                      │
│     description            TEXT (nullable)                   │
│     conditions             JSONB                             │
│     output_config          JSONB                             │
│     priority               INTEGER                           │
│     applies_to_level       INTEGER (0-4, nullable)           │
│     tags                   TEXT[]                            │
│     effective_from         TIMESTAMP (nullable)              │
│     effective_to           TIMESTAMP (nullable)              │
│     status                 VARCHAR(20) DEFAULT 'active'      │
│     created_at             TIMESTAMP                         │
│     updated_at             TIMESTAMP                         │
│     created_by             VARCHAR(100)                      │
│     updated_by             VARCHAR(100)                      │
├─────────────────────────────────────────────────────────────┤
│ Indexes:                                                     │
│  - PRIMARY KEY (rule_id)                                     │
│  - UNIQUE (rule_code)                                        │
│  - INDEX (applies_to_level)                                  │
│  - INDEX (status)                                            │
│  - INDEX (effective_from, effective_to)                      │
│  - INDEX (priority)                                          │
│  - INDEX (rule_code) (for fast lookups)                      │
├─────────────────────────────────────────────────────────────┤
│ Constraints:                                                 │
│  - CHECK (applies_to_level IS NULL OR                        │
│           (applies_to_level >= 0 AND applies_to_level <= 4))│
│  - CHECK (priority > 0)                                      │
│  - CHECK (status IN ('active', 'inactive', 'draft'))        │
│  - CHECK (effective_from < effective_to)                     │
└─────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────┐
│                   AUDIT_LOG (Future)                         │
├─────────────────────────────────────────────────────────────┤
│ PK  audit_id               UUID                              │
│     entity_type            VARCHAR(50) (entity/rule)         │
│     entity_id              UUID                              │
│     operation              VARCHAR(20) (CREATE/UPDATE/DELETE)│
│     changed_by             VARCHAR(100)                      │
│     changed_at             TIMESTAMP                         │
│     old_value              JSONB (nullable)                  │
│     new_value              JSONB                             │
│     change_description     TEXT                              │
├─────────────────────────────────────────────────────────────┤
│ Indexes:                                                     │
│  - PRIMARY KEY (audit_id)                                    │
│  - INDEX (entity_type, entity_id)                            │
│  - INDEX (changed_at)                                        │
│  - INDEX (changed_by)                                        │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Hierarchy Relationship Model

```
Hierarchy Levels (0-4):

┌───────────────────────────────────────────────────────────────┐
│ Level 0: Global Root                                          │
│  - Single global configuration root                           │
│  - parent_entity_id = NULL                                    │
│  - Examples: "Global Configuration"                           │
└───────────────────────────────────────────────────────────────┘
                          │
                          │ parent_entity_id (FK)
                          │
                          ▼
┌───────────────────────────────────────────────────────────────┐
│ Level 1: Regions                                              │
│  - Geographic or organizational regions                       │
│  - parent_entity_id = Global entity_id                        │
│  - Examples: "Europe", "North America", "Asia Pacific"        │
└───────────────────────────────────────────────────────────────┘
                          │
                          │ parent_entity_id (FK)
                          │
                          ▼
┌───────────────────────────────────────────────────────────────┐
│ Level 2: Countries                                            │
│  - Country-level configurations                               │
│  - parent_entity_id = Region entity_id                        │
│  - Examples: "Germany", "USA", "Japan"                        │
└───────────────────────────────────────────────────────────────┘
                          │
                          │ parent_entity_id (FK)
                          │
                          ▼
┌───────────────────────────────────────────────────────────────┐
│ Level 3: Cities                                               │
│  - City or location-level configurations                      │
│  - parent_entity_id = Country entity_id                       │
│  - Examples: "Munich", "New York", "Tokyo"                    │
└───────────────────────────────────────────────────────────────┘
                          │
                          │ parent_entity_id (FK)
                          │
                          ▼
┌───────────────────────────────────────────────────────────────┐
│ Level 4: Customers                                            │
│  - Individual customer/account configurations                 │
│  - parent_entity_id = City entity_id                          │
│  - Examples: "PharmaCorp GmbH", "TechStart Inc"               │
└───────────────────────────────────────────────────────────────┘

Hierarchy Constraints:
1. Level 0 entities MUST have parent_entity_id = NULL
2. Level 1-4 entities MUST have a parent_entity_id
3. Parent's hierarchy_level MUST be exactly (child_level - 1)
4. No circular references allowed
5. Soft deletion cascades to children (status = 'deleted')
```

### 4.3 Data Models

#### 4.3.1 Entity Model

```
Entity {
  // Identification
  entity_id: UUID (primary key, unique identifier)
  entity_code: String (unique business key, e.g., "CUSTOMER_PHARMACORP")
  display_name: String (human-readable name, e.g., "PharmaCorp GmbH")
  description: String (optional, detailed description)

  // Hierarchy
  parent_entity_id: UUID (nullable, references entities.entity_id)
  hierarchy_level: Integer (0-4, denormalized for performance)

  // Flexible Attributes
  attributes: JSONB (flexible key-value storage)
    Examples:
      {
        "country_code": "DE",
        "city_code": "MUC",
        "tier": "enterprise",
        "industry": "healthcare",
        "tax_rate": 0.19,
        "currency": "EUR"
      }

  // Classification
  tags: Array<String> (searchable labels)
    Examples: ["customer", "enterprise", "healthcare", "germany"]

  // Lifecycle
  status: Enum ("active", "inactive", "deleted")
  created_at: Timestamp (immutable)
  updated_at: Timestamp (updated on every change)
  created_by: String (username/user_id)
  updated_by: String (username/user_id)
}
```

#### 4.3.2 Rule Model

```
Rule {
  // Identification
  rule_id: UUID (primary key, unique identifier)
  rule_code: String (unique business key, e.g., "RULE_DE_VAT")
  rule_name: String (human-readable name, e.g., "Germany VAT Rate")
  description: String (optional, detailed description)

  // Applicability
  applies_to_level: Integer (0-4, nullable, which hierarchy level)
    null = applies to all levels
    0 = applies to global level
    1 = applies to region level
    etc.

  // Condition Logic
  conditions: JSONB (when does this rule apply?)
    Simple condition:
      {
        "operator": "equals",
        "field": "attributes.country_code",
        "value": "DE"
      }

    Complex condition with AND:
      {
        "operator": "and",
        "conditions": [
          {
            "operator": "equals",
            "field": "attributes.tier",
            "value": "enterprise"
          },
          {
            "operator": "in",
            "field": "attributes.industry",
            "value": ["healthcare", "finance"]
          }
        ]
      }

    Operators:
      - equals: field == value
      - not_equals: field != value
      - in: field in array
      - not_in: field not in array
      - gt: field > value
      - gte: field >= value
      - lt: field < value
      - lte: field <= value
      - exists: field is not null/undefined
      - matches: regex pattern match
      - and: all conditions must match
      - or: any condition must match

  // Output Configuration
  output_config: JSONB (what configuration to apply)
    Examples:
      {
        "tax_rate": 0.19,
        "payment_methods": ["credit_card", "sepa_debit"],
        "shipping_surcharge_percent": 10,
        "require_2fa": true
      }

  // Priority
  priority: Integer (conflict resolution, higher = later = wins)
    Examples:
      1-10: Global defaults
      11-20: Regional overrides
      21-30: Country overrides
      31-40: City overrides
      41-50: Customer overrides
      51-100: Special cases
      100+: Emergency overrides

  // Time-based Activation
  effective_from: Timestamp (nullable, rule activates at this time)
  effective_to: Timestamp (nullable, rule deactivates at this time)

  // Classification
  tags: Array<String> (searchable labels)
    Examples: ["germany", "vat", "taxation", "compliance"]

  // Lifecycle
  status: Enum ("active", "inactive", "draft")
  created_at: Timestamp (immutable)
  updated_at: Timestamp (updated on every change)
  created_by: String (username/user_id)
  updated_by: String (username/user_id)
}
```

#### 4.3.3 Evaluation Result Model

```
EvaluationResult {
  // Target Entity
  entity_id: UUID
  entity_code: String
  display_name: String
  hierarchy_level: Integer

  // Effective Configuration
  effective_config: JSONB (final merged configuration)
    Example:
      {
        "tax_rate": 0.19,
        "payment_methods": ["credit_card", "paypal", "sepa_debit"],
        "discount_percentage": 15,
        "require_2fa": true,
        "shipping_methods": ["standard", "express", "same_day"],
        "session_timeout_minutes": 15,
        ...
      }

  // Resolution Path (how we got here)
  resolution_path: Array<ResolutionStep>
    [
      {
        entity_id: UUID,
        entity_code: "GLOBAL",
        display_name: "Global Configuration",
        hierarchy_level: 0,
        rules_applied: 2
      },
      {
        entity_id: UUID,
        entity_code: "REGION_EU",
        display_name: "Europe",
        hierarchy_level: 1,
        rules_applied: 1
      },
      ...
    ]

  // Metadata
  metadata: {
    total_rules_evaluated: Integer (how many rules checked)
    total_rules_applied: Integer (how many rules matched)
    evaluation_time_ms: Integer (performance metric)
    cache_hit: Boolean (was result cached?)
    evaluated_at: Timestamp
  }
}
```

### 4.4 JSONB Schema Examples

#### 4.4.1 Entity Attributes Schema

```
Entity Attributes (Flexible Schema):

Global Level:
{
  "default_currency": "USD",
  "default_language": "en",
  "support_email": "support@example.com",
  "api_version": "v1"
}

Region Level:
{
  "timezone": "Europe/Brussels",
  "currency": "EUR",
  "gdpr_compliant": true,
  "data_residency": "EU",
  "languages": ["en", "de", "fr"]
}

Country Level:
{
  "country_code": "DE",
  "language": "de",
  "vat_rate": 0.19,
  "currency": "EUR",
  "business_hours": "9:00-18:00 CET",
  "emergency_number": "112",
  "iso_code": "DEU"
}

City Level:
{
  "city_code": "MUC",
  "state": "Bavaria",
  "postal_codes": ["80000-81999"],
  "local_timezone": "Europe/Berlin",
  "warehouse_location": "Munich Central Warehouse",
  "population": 1500000
}

Customer Level:
{
  "customer_id": "CUST-DE-001",
  "tier": "enterprise",
  "industry": "healthcare",
  "contract_type": "annual",
  "account_manager": "anna.schmidt@example.com",
  "hipaa_required": true,
  "annual_revenue": 5000000,
  "employee_count": 500
}
```

#### 4.4.2 Rule Conditions Schema

```
Simple Condition:
{
  "operator": "equals",
  "field": "attributes.country_code",
  "value": "DE"
}

Array Membership:
{
  "operator": "in",
  "field": "attributes.tier",
  "value": ["premium", "enterprise"]
}

Numeric Comparison:
{
  "operator": "gte",
  "field": "attributes.annual_revenue",
  "value": 1000000
}

Field Existence:
{
  "operator": "exists",
  "field": "attributes.hipaa_required"
}

Regex Pattern:
{
  "operator": "matches",
  "field": "attributes.customer_id",
  "value": "^CUST-DE-.*"
}

Boolean AND:
{
  "operator": "and",
  "conditions": [
    {
      "operator": "equals",
      "field": "attributes.country_code",
      "value": "DE"
    },
    {
      "operator": "in",
      "field": "attributes.tier",
      "value": ["premium", "enterprise"]
    }
  ]
}

Boolean OR:
{
  "operator": "or",
  "conditions": [
    {
      "operator": "equals",
      "field": "attributes.industry",
      "value": "healthcare"
    },
    {
      "operator": "equals",
      "field": "attributes.industry",
      "value": "finance"
    }
  ]
}

Nested Logic (AND of ORs):
{
  "operator": "and",
  "conditions": [
    {
      "operator": "equals",
      "field": "hierarchy_level",
      "value": 4
    },
    {
      "operator": "or",
      "conditions": [
        {
          "operator": "equals",
          "field": "attributes.tier",
          "value": "enterprise"
        },
        {
          "operator": "gte",
          "field": "attributes.annual_revenue",
          "value": 5000000
        }
      ]
    }
  ]
}
```

#### 4.4.3 Rule Output Config Schema

```
Tax Configuration:
{
  "tax_rate": 0.19,
  "tax_label": "MwSt.",
  "tax_id_required": true,
  "tax_id_format": "DE[0-9]{9}",
  "reverse_charge_enabled": true
}

Payment Configuration:
{
  "payment_methods": ["credit_card", "paypal", "sepa_debit", "invoice"],
  "default_payment": "sepa_debit",
  "invoice_terms_days": 14,
  "max_transaction_amount": 50000,
  "require_payment_verification": true
}

Security Configuration:
{
  "require_2fa": true,
  "password_min_length": 12,
  "password_require_special": true,
  "session_timeout_minutes": 15,
  "max_login_attempts": 5,
  "lockout_duration_minutes": 30,
  "password_rotation_days": 90
}

Feature Flags:
{
  "enable_analytics": true,
  "enable_marketing": false,
  "enable_data_export": true,
  "enable_api_access": true,
  "enable_webhook": true,
  "beta_features": ["ai_recommendations", "advanced_reporting"]
}

SLA Configuration:
{
  "sla_response_hours": 4,
  "sla_resolution_hours": 24,
  "priority_support": true,
  "dedicated_account_manager": true,
  "quarterly_business_review": true
}

Discount Configuration:
{
  "discount_percentage": 15,
  "volume_pricing": true,
  "promo_code": "ENTERPRISE2025",
  "max_discount_amount": 5000
}
```

---

## 5. Component Design

### 5.1 Handler Components

#### 5.1.1 Entity Handler

**Responsibilities**:
- HTTP request/response handling for entity operations
- Input validation (JSON parsing, required fields)
- Error response formatting
- HTTP status code selection

**Operations**:

| Operation | Method | Path | Description |
|-----------|--------|------|-------------|
| Create | POST | /v1/entities | Create new entity |
| Get | GET | /v1/entities/{id} | Get entity by ID |
| List | GET | /v1/entities | List entities with filters |
| Update | PUT | /v1/entities/{id} | Update existing entity |
| Delete | DELETE | /v1/entities/{id} | Soft delete entity |
| GetChildren | GET | /v1/entities/{id}/children | Get direct children |

**Request/Response Examples**:

Create Entity Request:
```
POST /v1/entities
Content-Type: application/json

{
  "entity_code": "CUSTOMER_ACME",
  "display_name": "ACME Corporation",
  "parent_entity_id": "city-uuid-here",
  "attributes": {
    "tier": "enterprise",
    "industry": "technology"
  },
  "tags": ["customer", "enterprise"],
  "created_by": "admin",
  "updated_by": "admin"
}
```

Create Entity Response:
```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "entity_id": "new-uuid-here",
  "entity_code": "CUSTOMER_ACME",
  "display_name": "ACME Corporation",
  "parent_entity_id": "city-uuid-here",
  "hierarchy_level": 4,
  "attributes": {...},
  "tags": ["customer", "enterprise"],
  "status": "active",
  "created_at": "2025-10-30T12:00:00Z",
  "updated_at": "2025-10-30T12:00:00Z",
  "created_by": "admin",
  "updated_by": "admin"
}
```

List Entities Request:
```
GET /v1/entities?hierarchy_level=4&status=active&limit=50&offset=0
```

List Entities Response:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "entities": [...],
  "total": 1247,
  "limit": 50,
  "offset": 0
}
```

#### 5.1.2 Rule Handler

**Responsibilities**:
- HTTP request/response handling for rule operations
- Condition and output_config JSON validation
- Priority and effective date validation
- Search and filtering support

**Operations**:

| Operation | Method | Path | Description |
|-----------|--------|------|-------------|
| Create | POST | /v1/rules | Create new rule |
| Get | GET | /v1/rules/{id} | Get rule by ID |
| List | GET | /v1/rules | List rules with filters |
| Update | PUT | /v1/rules/{id} | Update existing rule |
| Delete | DELETE | /v1/rules/{id} | Delete rule |
| Test | POST | /v1/rules/test | Test rule against attributes |

**Request/Response Examples**:

Create Rule Request:
```
POST /v1/rules
Content-Type: application/json

{
  "rule_code": "RULE_ENTERPRISE_DISCOUNT",
  "rule_name": "Enterprise Customer Discount",
  "conditions": {
    "operator": "equals",
    "field": "attributes.tier",
    "value": "enterprise"
  },
  "output_config": {
    "discount_percentage": 15,
    "free_shipping": true
  },
  "priority": 40,
  "applies_to_level": 4,
  "tags": ["discount", "enterprise"],
  "created_by": "sales",
  "updated_by": "sales"
}
```

Create Rule Response:
```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "rule_id": "rule-uuid-here",
  "rule_code": "RULE_ENTERPRISE_DISCOUNT",
  ...
}
```

Test Rule Request:
```
POST /v1/rules/test
Content-Type: application/json

{
  "rule_id": "rule-uuid-here",
  "entity_attributes": {
    "tier": "enterprise",
    "industry": "healthcare"
  }
}
```

Test Rule Response:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "matches": true,
  "output_config": {
    "discount_percentage": 15,
    "free_shipping": true
  }
}
```

#### 5.1.3 Evaluation Handler

**Responsibilities**:
- Orchestrate configuration evaluation for an entity
- Call evaluation service to compose configuration
- Format evaluation result for HTTP response
- Performance tracking

**Operations**:

| Operation | Method | Path | Description |
|-----------|--------|------|-------------|
| Evaluate | POST | /v1/evaluate | Get effective config for entity |

**Request/Response Examples**:

Evaluate Request:
```
POST /v1/evaluate
Content-Type: application/json

{
  "entity_id": "pharmacorp-uuid-here"
}
```

Evaluate Response:
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "entity_id": "pharmacorp-uuid-here",
  "effective_config": {
    "tax_rate": 0.19,
    "payment_methods": ["credit_card", "sepa_debit"],
    "discount_percentage": 15,
    "require_2fa": true,
    ...
  },
  "resolution_path": [
    {
      "entity_id": "global-uuid",
      "entity_code": "GLOBAL",
      "display_name": "Global Configuration",
      "hierarchy_level": 0,
      "rules_applied": 2
    },
    ...
  ],
  "metadata": {
    "total_rules_evaluated": 11,
    "total_rules_applied": 11,
    "evaluation_time_ms": 45,
    "cache_hit": false
  }
}
```

### 5.2 Service Components

#### 5.2.1 Entity Service

**Responsibilities**:
- Business logic for entity management
- Hierarchy validation and relationship management
- Prevent circular references
- Cascade operations (soft delete propagation)

**Key Methods**:

```
Create(entity) -> (entity, error)
  - Validate hierarchy_level (0-4)
  - Validate parent relationship
    - If level = 0, parent must be nil
    - If level > 0, parent must exist and be at (level - 1)
  - Check entity_code uniqueness
  - Validate attributes JSONB
  - Call repository.Create()

GetByID(id) -> (entity, error)
  - Call repository.GetByID()
  - Return entity or not found error

Update(entity) -> (entity, error)
  - Validate entity exists
  - Validate hierarchy consistency (can't change parent to create cycle)
  - Validate attributes JSONB
  - Call repository.Update()

Delete(id, deleted_by) -> error
  - Soft delete entity (status = 'deleted')
  - Optionally cascade to children (recursive soft delete)
  - Call repository.Delete()

List(filters) -> (entities, error)
  - Validate filters
  - Call repository.List()

ValidateHierarchy(entity_id) -> error
  - Walk ancestor chain
  - Ensure no circular references
  - Ensure parent levels are correct
```

#### 5.2.2 Rule Service

**Responsibilities**:
- Business logic for rule management
- Condition and output_config validation
- Effective date validation
- Rule search and filtering

**Key Methods**:

```
Create(rule) -> (rule, error)
  - Validate applies_to_level (0-4 or null)
  - Validate priority > 0
  - Validate conditions JSON structure
  - Validate output_config is valid JSON
  - Validate effective_from < effective_to
  - Check rule_code uniqueness
  - Call repository.Create()

GetByID(id) -> (rule, error)
  - Call repository.GetByID()
  - Return rule or not found error

Update(rule) -> (rule, error)
  - Validate rule exists
  - Validate conditions and output_config
  - Validate effective dates
  - Call repository.Update()

Delete(id) -> error
  - Hard delete rule
  - Call repository.Delete()

List(filters) -> (rules, error)
  - Validate filters
  - Call repository.List()

Search(query) -> (rules, error)
  - Search by rule_code, rule_name, tags
  - Call repository with search filters
```

#### 5.2.3 Evaluation Service

**Responsibilities**:
- Orchestrate configuration evaluation
- Coordinate hierarchy, rule, and condition components
- Merge configurations by priority
- Build resolution path and metadata

**Key Methods**:

```
Compose(entity_id) -> (EvaluationResult, error)
  1. Get target entity
     - entityRepo.GetByID(entity_id)

  2. Build ancestor chain
     - hierarchyWalker.GetAncestorChain(entity)
     - Returns: [Global, Region, Country, City, Customer]

  3. For each hierarchy level (0 to 4):
     - Get active rules for level
       - ruleRepo.GetActiveRulesForLevel(level, current_time)

     - For each rule:
       - Evaluate conditions
         - conditionEvaluator.Evaluate(rule.conditions, entity)

       - If matches, add to applicable_rules[]

  4. Sort applicable_rules by priority (ascending)

  5. Merge configurations
     - compositionEngine.Merge(applicable_rules)
     - Returns: final effective_config

  6. Build response
     - Create EvaluationResult
     - Include resolution_path (hierarchy with rule counts)
     - Include metadata (timing, counts)
     - Return result
```

### 5.3 Algorithm Components

#### 5.3.1 Hierarchy Walker

**Responsibilities**:
- Navigate entity hierarchy tree
- Build ancestor chains (walk upwards)
- Find descendants (walk downwards)
- Validate hierarchy integrity

**Key Algorithms**:

```
GetAncestorChain(entity) -> []Entity
  Algorithm:
    1. Initialize ancestors = []
    2. current = entity
    3. While current is not nil:
       a. Prepend current to ancestors (reverse order)
       b. If current.parent_entity_id is nil:
          - Break (reached root)
       c. current = GetEntityByID(current.parent_entity_id)
    4. Return ancestors (from root to entity)

  Example:
    Input: PharmaCorp (level 4)
    Output: [Global(0), Europe(1), Germany(2), Munich(3), PharmaCorp(4)]

  Performance: O(h) where h is hierarchy depth (max 5)

GetDescendants(entity_id) -> []Entity
  Algorithm:
    1. Initialize descendants = []
    2. queue = [entity_id]
    3. While queue is not empty:
       a. current_id = queue.pop()
       b. children = GetChildrenByParentID(current_id)
       c. For each child:
          - descendants.append(child)
          - queue.append(child.entity_id)
    4. Return descendants

  Performance: O(n) where n is total descendants

ValidateHierarchy(entity_id) -> error
  Algorithm:
    1. visited = Set()
    2. current = GetEntityByID(entity_id)
    3. While current is not nil:
       a. If current.entity_id in visited:
          - Return error "circular reference detected"
       b. visited.add(current.entity_id)
       c. If current.parent_entity_id is nil:
          - Break
       d. parent = GetEntityByID(current.parent_entity_id)
       e. If parent.hierarchy_level != (current.hierarchy_level - 1):
          - Return error "invalid hierarchy level"
       f. current = parent
    4. Return nil (valid)

  Performance: O(h) where h is hierarchy depth
```

#### 5.3.2 Condition Evaluator

**Responsibilities**:
- Evaluate rule conditions against entity attributes
- Support 10 operators (equals, not_equals, in, not_in, gt, gte, lt, lte, exists, matches)
- Handle boolean logic (AND, OR, nested conditions)
- Type-aware comparison

**Key Algorithms**:

```
Evaluate(condition, entity) -> bool
  Algorithm:
    1. operator = condition["operator"]

    2. If operator is "and":
       a. For each sub_condition in condition["conditions"]:
          - result = Evaluate(sub_condition, entity)
          - If result is false:
            - Return false (short-circuit)
       b. Return true (all matched)

    3. If operator is "or":
       a. For each sub_condition in condition["conditions"]:
          - result = Evaluate(sub_condition, entity)
          - If result is true:
            - Return true (short-circuit)
       b. Return false (none matched)

    4. Otherwise (leaf condition):
       a. field_path = condition["field"]
       b. expected_value = condition["value"]
       c. actual_value = ExtractField(entity, field_path)

       d. Switch on operator:
          - "equals": return actual_value == expected_value
          - "not_equals": return actual_value != expected_value
          - "in": return actual_value in expected_value (array)
          - "not_in": return actual_value not in expected_value
          - "gt": return actual_value > expected_value
          - "gte": return actual_value >= expected_value
          - "lt": return actual_value < expected_value
          - "lte": return actual_value <= expected_value
          - "exists": return actual_value is not nil
          - "matches": return Regex(expected_value).Match(actual_value)

ExtractField(entity, field_path) -> value
  Algorithm:
    1. parts = field_path.split(".")
       Example: "attributes.country_code" -> ["attributes", "country_code"]

    2. current = entity (as JSON)
    3. For each part in parts:
       a. If current is not an object:
          - Return nil
       b. current = current[part]
       c. If current is nil:
          - Return nil

    4. Return current

  Examples:
    ExtractField(entity, "hierarchy_level") -> 4
    ExtractField(entity, "attributes.tier") -> "enterprise"
    ExtractField(entity, "attributes.nested.value") -> "xyz"

Type-Aware Comparison:
  - Strings: lexicographic comparison
  - Numbers: numeric comparison
  - Booleans: equality only
  - Arrays: membership testing (in/not_in)
  - Nulls: exists operator
```

#### 5.3.3 Composition Engine

**Responsibilities**:
- Merge multiple rule output_configs into single configuration
- Priority-based conflict resolution
- Deep merge for nested objects
- Array replacement strategy

**Key Algorithms**:

```
Merge(rules) -> JSONB
  Algorithm:
    1. Sort rules by priority (ascending)
       - Lower priority rules applied first
       - Higher priority rules override

    2. result = {} (empty object)

    3. For each rule in sorted_rules:
       a. output_config = rule.output_config
       b. result = DeepMerge(result, output_config)

    4. Return result

DeepMerge(base, overlay) -> JSONB
  Algorithm:
    1. result = Clone(base)

    2. For each key in overlay:
       a. overlay_value = overlay[key]
       b. base_value = result[key]

       c. If overlay_value is null:
          - Delete result[key]
          - Continue

       d. If base_value is not an object OR overlay_value is not an object:
          - result[key] = overlay_value (replace)
          - Continue

       e. If both are objects:
          - result[key] = DeepMerge(base_value, overlay_value) (recursive)

       f. If overlay_value is an array:
          - result[key] = overlay_value (replace entire array)

    3. Return result

Examples:

  Rule 1 (Priority 10):
    { "tax_rate": 0.10, "features": ["basic"] }

  Rule 2 (Priority 20):
    { "tax_rate": 0.19, "features": ["basic", "advanced"] }

  Result:
    { "tax_rate": 0.19, "features": ["basic", "advanced"] }
    (Rule 2 overrides tax_rate and features)

  ---

  Rule 1 (Priority 10):
    { "security": { "require_2fa": false, "session_timeout": 30 } }

  Rule 2 (Priority 20):
    { "security": { "require_2fa": true } }

  Result:
    { "security": { "require_2fa": true, "session_timeout": 30 } }
    (Deep merge: require_2fa overridden, session_timeout preserved)
```

### 5.4 Repository Components

#### 5.4.1 Entity Repository

**Responsibilities**:
- Data access for entities table
- SQL query construction and execution
- Result mapping to domain models
- Filter support

**Key Methods**:

```
Create(entity) -> error
  SQL:
    INSERT INTO entities (
      entity_id, parent_entity_id, hierarchy_level, entity_code,
      display_name, attributes, tags, status,
      created_at, updated_at, created_by, updated_by
    ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12)

  Parameters:
    - Generate UUID if not provided
    - Set created_at = updated_at = NOW()
    - Convert tags to PostgreSQL array
    - Convert attributes to JSONB

GetByID(id) -> (entity, error)
  SQL:
    SELECT * FROM entities
    WHERE entity_id = $1 AND status != 'deleted'

  Result Mapping:
    - Scan columns into entity struct
    - Handle nullable parent_entity_id
    - Parse JSONB attributes
    - Parse array tags

List(filters) -> ([]entity, error)
  SQL (dynamic):
    SELECT * FROM entities
    WHERE status != 'deleted'
      [AND parent_entity_id = $1]
      [AND hierarchy_level = $2]
      [AND status = $3]
    ORDER BY hierarchy_level, entity_code
    [LIMIT $n]
    [OFFSET $m]

  Query Builder:
    - Start with base query
    - Add filter conditions dynamically
    - Build parameter array
    - Execute with parameters

Update(entity) -> error
  SQL:
    UPDATE entities SET
      parent_entity_id = $2,
      hierarchy_level = $3,
      entity_code = $4,
      display_name = $5,
      attributes = $6,
      tags = $7,
      status = $8,
      updated_at = $9,
      updated_by = $10
    WHERE entity_id = $1

  Validation:
    - Check rows_affected > 0
    - Return "not found" if 0 rows updated

Delete(id, deleted_by) -> error
  SQL (soft delete):
    UPDATE entities SET
      status = 'deleted',
      updated_at = $2,
      updated_by = $3
    WHERE entity_id = $1
```

#### 5.4.2 Rule Repository

**Responsibilities**:
- Data access for rules table
- Active rule filtering (status + effective dates)
- Priority ordering
- Filter support

**Key Methods**:

```
Create(rule) -> error
  SQL:
    INSERT INTO rules (
      rule_id, rule_code, rule_name, conditions, output_config,
      priority, applies_to_level, tags, effective_from, effective_to,
      status, created_at, updated_at, created_by, updated_by
    ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15)

GetByID(id) -> (rule, error)
  SQL:
    SELECT * FROM rules
    WHERE rule_id = $1

GetActiveRulesForLevel(level, current_time) -> ([]rule, error)
  SQL:
    SELECT * FROM rules
    WHERE applies_to_level = $1
      AND status = 'active'
      AND (effective_from IS NULL OR effective_from <= $2)
      AND (effective_to IS NULL OR effective_to > $2)
    ORDER BY priority ASC

  Purpose:
    - Get all active rules for a specific hierarchy level
    - Filter by effective dates (time-based activation)
    - Sort by priority for composition engine

List(filters) -> ([]rule, error)
  SQL (dynamic):
    SELECT * FROM rules
    WHERE 1=1
      [AND applies_to_level = $1]
      [AND status = $2]
    ORDER BY priority
    [LIMIT $n]
    [OFFSET $m]

Update(rule) -> error
  SQL:
    UPDATE rules SET
      rule_code = $2,
      rule_name = $3,
      conditions = $4,
      output_config = $5,
      priority = $6,
      applies_to_level = $7,
      tags = $8,
      effective_from = $9,
      effective_to = $10,
      status = $11,
      updated_at = $12,
      updated_by = $13
    WHERE rule_id = $1

Delete(id) -> error
  SQL (hard delete):
    DELETE FROM rules WHERE rule_id = $1
```

---

## 6. Sequence Diagrams

### 6.1 Entity Creation Sequence

```
Client          HTTP           Entity         Entity         Database
               Handler        Service        Repository
  │               │              │              │               │
  │  POST         │              │              │               │
  │  /v1/entities │              │              │               │
  ├──────────────>│              │              │               │
  │               │              │              │               │
  │               │ Parse JSON   │              │               │
  │               │ Validate     │              │               │
  │               │              │              │               │
  │               │ Create()     │              │               │
  │               ├─────────────>│              │               │
  │               │              │              │               │
  │               │              │ Validate     │               │
  │               │              │ Hierarchy    │               │
  │               │              │              │               │
  │               │              │ GetByCode()  │               │
  │               │              ├─────────────>│               │
  │               │              │              │ SELECT        │
  │               │              │              ├──────────────>│
  │               │              │              │ Not Found     │
  │               │              │              │<──────────────┤
  │               │              │ OK (unique)  │               │
  │               │              │<─────────────┤               │
  │               │              │              │               │
  │               │              │ Create()     │               │
  │               │              ├─────────────>│               │
  │               │              │              │ INSERT        │
  │               │              │              ├──────────────>│
  │               │              │              │ Success       │
  │               │              │              │<──────────────┤
  │               │              │ entity       │               │
  │               │              │<─────────────┤               │
  │               │ entity       │              │               │
  │               │<─────────────┤              │               │
  │               │              │              │               │
  │               │ 201 Created  │              │               │
  │               │ + JSON       │              │               │
  │<──────────────┤              │              │               │
  │               │              │              │               │
```

### 6.2 Configuration Evaluation Sequence

```
Client       HTTP        Evaluation    Entity      Hierarchy    Rule        Condition    Composition
            Handler      Service       Repository  Walker       Repository  Evaluator    Engine
  │            │            │             │           │            │            │            │
  │ POST       │            │             │           │            │            │            │
  │ /v1/       │            │             │           │            │            │            │
  │ evaluate   │            │             │           │            │            │            │
  ├───────────>│            │             │           │            │            │            │
  │            │            │             │           │            │            │            │
  │            │ Compose()  │             │           │            │            │            │
  │            ├───────────>│             │           │            │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ GetByID()   │           │            │            │            │
  │            │            ├────────────>│           │            │            │            │
  │            │            │             │ SELECT    │            │            │            │
  │            │            │             ├──────────>│            │            │            │
  │            │            │ entity      │           │            │            │            │
  │            │            │<────────────┤           │            │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ GetAncestorChain()      │            │            │            │
  │            │            ├────────────────────────>│            │            │            │
  │            │            │             │           │ Recursive  │            │            │
  │            │            │             │           │ Walk Up    │            │            │
  │            │            │ [Global,    │           │            │            │            │
  │            │            │  Region,    │           │            │            │            │
  │            │            │  Country,   │           │            │            │            │
  │            │            │  City,      │           │            │            │            │
  │            │            │  Customer]  │           │            │            │            │
  │            │            │<────────────────────────┤            │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ For each level (0-4)    │            │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ GetActiveRulesForLevel()│            │            │            │
  │            │            ├────────────────────────────────────>│            │            │
  │            │            │             │           │            │ SELECT     │            │
  │            │            │             │           │            │ + Filters  │            │
  │            │            │ []rules     │           │            │            │            │
  │            │            │<────────────────────────────────────┤            │            │
  │            │            │             │           │            │            │            │
  │            │            │ For each rule           │            │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ Evaluate(condition, entity)          │            │            │
  │            │            ├──────────────────────────────────────────────────>│            │
  │            │            │             │           │            │            │ Extract    │
  │            │            │             │           │            │            │ Fields     │
  │            │            │             │           │            │            │ Apply      │
  │            │            │             │           │            │            │ Operators  │
  │            │            │ true/false  │           │            │            │            │
  │            │            │<──────────────────────────────────────────────────┤            │
  │            │            │             │           │            │            │            │
  │            │            │ If true, add to applicable_rules     │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ Sort by priority        │            │            │            │
  │            │            │             │           │            │            │            │
  │            │            │ Merge(applicable_rules) │            │            │            │
  │            │            ├────────────────────────────────────────────────────────────────>│
  │            │            │             │           │            │            │            │
  │            │            │             │           │            │            │  Deep      │
  │            │            │             │           │            │            │  Merge by  │
  │            │            │             │           │            │            │  Priority  │
  │            │            │ effective_config        │            │            │            │
  │            │            │<────────────────────────────────────────────────────────────────┤
  │            │            │             │           │            │            │            │
  │            │            │ Build EvaluationResult  │            │            │            │
  │            │            │ (config, path, metadata)│            │            │            │
  │            │ result     │             │           │            │            │            │
  │            │<───────────┤             │           │            │            │            │
  │            │            │             │           │            │            │            │
  │            │ 200 OK     │             │           │            │            │            │
  │            │ + JSON     │             │           │            │            │            │
  │<───────────┤            │             │           │            │            │            │
  │            │            │             │           │            │            │            │
```

### 6.3 Rule Creation and Testing Sequence

```
Client       HTTP        Rule          Rule         Validation    Database
            Handler     Service       Repository    Service
  │            │           │             │              │            │
  │ POST       │           │             │              │            │
  │ /v1/rules  │           │             │              │            │
  ├───────────>│           │             │              │            │
  │            │           │             │              │            │
  │            │ Create()  │             │              │            │
  │            ├──────────>│             │              │            │
  │            │           │             │              │            │
  │            │           │ ValidateConditions()       │            │
  │            │           ├───────────────────────────>│            │
  │            │           │ OK          │              │            │
  │            │           │<───────────────────────────┤            │
  │            │           │             │              │            │
  │            │           │ ValidateOutputConfig()     │            │
  │            │           ├───────────────────────────>│            │
  │            │           │ OK          │              │            │
  │            │           │<───────────────────────────┤            │
  │            │           │             │              │            │
  │            │           │ GetByCode() │              │            │
  │            │           ├────────────>│              │            │
  │            │           │             │ SELECT       │            │
  │            │           │             ├─────────────>│            │
  │            │           │             │ Not Found    │            │
  │            │           │             │<─────────────┤            │
  │            │           │ OK (unique) │              │            │
  │            │           │<────────────┤              │            │
  │            │           │             │              │            │
  │            │           │ Create()    │              │            │
  │            │           ├────────────>│              │            │
  │            │           │             │ INSERT       │            │
  │            │           │             ├─────────────>│            │
  │            │           │             │ Success      │            │
  │            │           │             │<─────────────┤            │
  │            │           │ rule        │              │            │
  │            │           │<────────────┤              │            │
  │            │ rule      │             │              │            │
  │            │<──────────┤             │              │            │
  │            │           │             │              │            │
  │            │ 201       │             │              │            │
  │            │ Created   │             │              │            │
  │<───────────┤           │             │              │            │
  │            │           │             │              │            │
  │            │           │             │              │            │
  │ POST       │           │             │              │            │
  │ /v1/rules/ │           │             │              │            │
  │ test       │           │             │              │            │
  ├───────────>│           │             │              │            │
  │            │           │             │              │            │
  │            │ TestRule()│             │              │            │
  │            ├──────────>│             │              │            │
  │            │           │             │              │            │
  │            │           │ GetByID()   │              │            │
  │            │           ├────────────>│              │            │
  │            │           │ rule        │              │            │
  │            │           │<────────────┤              │            │
  │            │           │             │              │            │
  │            │           │ Evaluate(condition, test_attrs)         │
  │            │           │ (using ConditionEvaluator) │            │
  │            │           │             │              │            │
  │            │ result    │             │              │            │
  │            │ (matches, │             │              │            │
  │            │  config)  │             │              │            │
  │            │<──────────┤             │              │            │
  │            │           │             │              │            │
  │            │ 200 OK    │             │              │            │
  │<───────────┤           │             │              │            │
  │            │           │             │              │            │
```

### 6.4 Hierarchy Validation Sequence

```
Client       HTTP        Entity       Hierarchy      Entity        Database
            Handler     Service       Walker        Repository
  │            │           │             │              │             │
  │ PUT        │           │             │              │             │
  │ /v1/       │           │             │              │             │
  │ entities/  │           │             │              │             │
  │ {id}       │           │             │              │             │
  ├───────────>│           │             │              │             │
  │            │           │             │              │             │
  │            │ Update()  │             │              │             │
  │            ├──────────>│             │              │             │
  │            │           │             │              │             │
  │            │           │ GetByID(id) │              │             │
  │            │           ├────────────────────────────>│             │
  │            │           │             │              │ SELECT      │
  │            │           │             │              ├────────────>│
  │            │           │ current     │              │             │
  │            │           │ entity      │              │             │
  │            │           │<────────────────────────────┤             │
  │            │           │             │              │             │
  │            │           │ If parent_entity_id changed │             │
  │            │           │             │              │             │
  │            │           │ ValidateHierarchy(new_parent)             │
  │            │           ├────────────>│              │             │
  │            │           │             │              │             │
  │            │           │             │ Walk up to   │             │
  │            │           │             │ root         │             │
  │            │           │             │              │             │
  │            │           │             │ GetByID()    │             │
  │            │           │             │ (recursive)  │             │
  │            │           │             ├─────────────>│             │
  │            │           │             │              │ SELECT      │
  │            │           │             │              ├────────────>│
  │            │           │             │              │             │
  │            │           │             │ Check for    │             │
  │            │           │             │ cycles       │             │
  │            │           │             │ (visited set)│             │
  │            │           │             │              │             │
  │            │           │ OK or Error │              │             │
  │            │           │<────────────┤              │             │
  │            │           │             │              │             │
  │            │           │ If OK:      │              │             │
  │            │           │ Update()    │              │             │
  │            │           ├────────────────────────────>│             │
  │            │           │             │              │ UPDATE      │
  │            │           │             │              ├────────────>│
  │            │           │             │              │ Success     │
  │            │           │             │              │<────────────┤
  │            │           │ entity      │              │             │
  │            │           │<────────────────────────────┤             │
  │            │ entity    │             │              │             │
  │            │<──────────┤             │              │             │
  │            │           │             │              │             │
  │            │ 200 OK    │             │              │             │
  │<───────────┤           │             │              │             │
  │            │           │             │              │             │
```

---

## 7. API Design

### 7.1 RESTful Endpoints

#### 7.1.1 Entity Endpoints

| Method | Path | Description | Request Body | Response |
|--------|------|-------------|--------------|----------|
| POST | /v1/entities | Create entity | Entity JSON | 201 Created + Entity |
| GET | /v1/entities/{id} | Get entity by ID | None | 200 OK + Entity |
| GET | /v1/entities | List entities | Query params | 200 OK + Array |
| PUT | /v1/entities/{id} | Update entity | Entity JSON | 200 OK + Entity |
| DELETE | /v1/entities/{id} | Delete entity | None | 204 No Content |
| GET | /v1/entities/{id}/children | Get children | None | 200 OK + Array |

**Query Parameters for List**:
- `parent_id`: Filter by parent entity ID
- `hierarchy_level`: Filter by level (0-4)
- `status`: Filter by status (active, inactive, deleted)
- `limit`: Max results (default 100, max 1000)
- `offset`: Pagination offset (default 0)
- `search`: Search in entity_code and display_name

#### 7.1.2 Rule Endpoints

| Method | Path | Description | Request Body | Response |
|--------|------|-------------|--------------|----------|
| POST | /v1/rules | Create rule | Rule JSON | 201 Created + Rule |
| GET | /v1/rules/{id} | Get rule by ID | None | 200 OK + Rule |
| GET | /v1/rules | List rules | Query params | 200 OK + Array |
| PUT | /v1/rules/{id} | Update rule | Rule JSON | 200 OK + Rule |
| DELETE | /v1/rules/{id} | Delete rule | None | 204 No Content |
| POST | /v1/rules/test | Test rule | Test Request | 200 OK + Test Result |

**Query Parameters for List**:
- `applies_to_level`: Filter by hierarchy level
- `status`: Filter by status (active, inactive, draft)
- `active_only`: Filter by active status and effective dates (boolean)
- `limit`: Max results (default 100, max 1000)
- `offset`: Pagination offset (default 0)
- `search`: Search in rule_code, rule_name, tags

#### 7.1.3 Evaluation Endpoints

| Method | Path | Description | Request Body | Response |
|--------|------|-------------|--------------|----------|
| POST | /v1/evaluate | Evaluate configuration | `{"entity_id": "uuid"}` | 200 OK + EvaluationResult |

#### 7.1.4 Health Check Endpoint

| Method | Path | Description | Request Body | Response |
|--------|------|-------------|--------------|----------|
| GET | /health | Health check | None | 200 OK + Status |

### 7.2 Request/Response Schemas

#### 7.2.1 Entity Create Request

```json
{
  "entity_code": "CUSTOMER_ACME",
  "display_name": "ACME Corporation",
  "description": "Technology company based in Munich",
  "parent_entity_id": "city-uuid-here",
  "attributes": {
    "tier": "enterprise",
    "industry": "technology",
    "contract_type": "annual"
  },
  "tags": ["customer", "enterprise", "technology"],
  "created_by": "admin",
  "updated_by": "admin"
}
```

#### 7.2.2 Entity Response

```json
{
  "entity_id": "new-uuid-here",
  "entity_code": "CUSTOMER_ACME",
  "display_name": "ACME Corporation",
  "description": "Technology company based in Munich",
  "parent_entity_id": "city-uuid-here",
  "hierarchy_level": 4,
  "attributes": {
    "tier": "enterprise",
    "industry": "technology",
    "contract_type": "annual"
  },
  "tags": ["customer", "enterprise", "technology"],
  "status": "active",
  "created_at": "2025-10-30T12:00:00Z",
  "updated_at": "2025-10-30T12:00:00Z",
  "created_by": "admin",
  "updated_by": "admin"
}
```

#### 7.2.3 Entity List Response

```json
{
  "entities": [
    {
      "entity_id": "...",
      "entity_code": "...",
      ...
    }
  ],
  "total": 1247,
  "limit": 50,
  "offset": 0
}
```

#### 7.2.4 Rule Create Request

```json
{
  "rule_code": "RULE_ENTERPRISE_DISCOUNT",
  "rule_name": "Enterprise Customer Discount",
  "description": "15% discount for enterprise tier customers",
  "conditions": {
    "operator": "equals",
    "field": "attributes.tier",
    "value": "enterprise"
  },
  "output_config": {
    "discount_percentage": 15,
    "free_shipping": true,
    "priority_support": true
  },
  "priority": 40,
  "applies_to_level": 4,
  "effective_from": "2025-11-01T00:00:00Z",
  "effective_to": null,
  "tags": ["discount", "enterprise", "promotion"],
  "created_by": "sales",
  "updated_by": "sales"
}
```

#### 7.2.5 Rule Response

```json
{
  "rule_id": "rule-uuid-here",
  "rule_code": "RULE_ENTERPRISE_DISCOUNT",
  "rule_name": "Enterprise Customer Discount",
  "description": "15% discount for enterprise tier customers",
  "conditions": {...},
  "output_config": {...},
  "priority": 40,
  "applies_to_level": 4,
  "effective_from": "2025-11-01T00:00:00Z",
  "effective_to": null,
  "tags": ["discount", "enterprise", "promotion"],
  "status": "active",
  "created_at": "2025-10-30T12:00:00Z",
  "updated_at": "2025-10-30T12:00:00Z",
  "created_by": "sales",
  "updated_by": "sales"
}
```

#### 7.2.6 Evaluation Request

```json
{
  "entity_id": "pharmacorp-uuid-here"
}
```

#### 7.2.7 Evaluation Response

```json
{
  "entity_id": "pharmacorp-uuid-here",
  "effective_config": {
    "tax_rate": 0.19,
    "payment_methods": ["credit_card", "sepa_debit", "invoice"],
    "discount_percentage": 15,
    "require_2fa": true,
    "shipping_methods": ["standard", "express", "same_day"],
    "free_shipping": true
  },
  "resolution_path": [
    {
      "entity_id": "global-uuid",
      "entity_code": "GLOBAL",
      "display_name": "Global Configuration",
      "hierarchy_level": 0,
      "rules_applied": 2
    },
    {
      "entity_id": "europe-uuid",
      "entity_code": "REGION_EU",
      "display_name": "Europe",
      "hierarchy_level": 1,
      "rules_applied": 1
    },
    {
      "entity_id": "germany-uuid",
      "entity_code": "COUNTRY_DE",
      "display_name": "Germany",
      "hierarchy_level": 2,
      "rules_applied": 3
    },
    {
      "entity_id": "munich-uuid",
      "entity_code": "CITY_MUNICH",
      "display_name": "Munich",
      "hierarchy_level": 3,
      "rules_applied": 2
    },
    {
      "entity_id": "pharmacorp-uuid",
      "entity_code": "CUSTOMER_PHARMACORP",
      "display_name": "PharmaCorp GmbH",
      "hierarchy_level": 4,
      "rules_applied": 3
    }
  ],
  "metadata": {
    "total_rules_evaluated": 11,
    "total_rules_applied": 11,
    "evaluation_time_ms": 45,
    "cache_hit": false,
    "evaluated_at": "2025-10-30T12:00:00Z"
  }
}
```

#### 7.2.8 Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Entity code must be unique",
    "details": {
      "field": "entity_code",
      "value": "CUSTOMER_ACME",
      "constraint": "unique"
    },
    "request_id": "req-uuid-here",
    "timestamp": "2025-10-30T12:00:00Z"
  }
}
```

**Error Codes**:
- `VALIDATION_ERROR`: Input validation failed
- `NOT_FOUND`: Resource not found
- `CONFLICT`: Resource already exists
- `INTERNAL_ERROR`: Server error
- `UNAUTHORIZED`: Authentication required (future)
- `FORBIDDEN`: Insufficient permissions (future)

### 7.3 HTTP Status Codes

| Status Code | Meaning | Usage |
|-------------|---------|-------|
| 200 OK | Success | GET, PUT operations |
| 201 Created | Resource created | POST operations |
| 204 No Content | Success, no body | DELETE operations |
| 400 Bad Request | Invalid input | Validation failures |
| 404 Not Found | Resource not found | GET/PUT/DELETE on missing resource |
| 409 Conflict | Resource conflict | Duplicate entity_code, rule_code |
| 500 Internal Server Error | Server error | Unexpected errors |

---

## 8. Security Architecture

### 8.1 Current Security Measures

#### 8.1.1 CORS (Cross-Origin Resource Sharing)

**Implementation**:
- Allow-Origin: Dynamic based on request origin
- Allow-Methods: GET, POST, PUT, DELETE, OPTIONS, PATCH
- Allow-Headers: Content-Type, Authorization, X-Request-ID
- Allow-Credentials: true
- Preflight caching: 24 hours

**Purpose**: Enable controlled cross-origin requests from web UI

#### 8.1.2 SQL Injection Prevention

**Implementation**:
- All database queries use parameterized statements
- No string concatenation for SQL building
- PostgreSQL prepared statements via lib/pq

**Example**:
```sql
-- Safe (parameterized)
SELECT * FROM entities WHERE entity_id = $1

-- Unsafe (concatenation) - NOT USED
SELECT * FROM entities WHERE entity_id = '" + user_input + "'"
```

#### 8.1.3 Input Validation

**Implementation**:
- JSON schema validation for all requests
- UUID format validation
- Enum validation for status, hierarchy_level
- JSONB validation for attributes, conditions, output_config
- Field length limits

#### 8.1.4 Audit Logging

**Implementation**:
- All SQL queries logged with parameters
- created_by and updated_by tracked on all records
- Timestamps on all create/update operations

**Future Enhancement**: Dedicated audit_log table

### 8.2 Future Security Enhancements

#### 8.2.1 Authentication

**Planned Implementation**:
- JWT (JSON Web Token) based authentication
- OAuth 2.0 integration
- API key support for programmatic access

**Flow**:
1. Client authenticates with identity provider
2. Receives JWT with claims (user_id, roles, permissions)
3. Includes JWT in Authorization header
4. Server validates JWT signature and expiration
5. Extracts user_id for audit trail

#### 8.2.2 Authorization

**Planned Implementation**:
- Role-based access control (RBAC)
- Permission model (read, write, delete, admin)
- Hierarchical permissions (region admin can only manage their region)

**Roles**:
- **System Admin**: Full access to all resources
- **Region Admin**: Manage entities and rules within region
- **Country Admin**: Manage entities and rules within country
- **Rule Manager**: Create and update rules
- **Read-Only**: View entities and configurations

#### 8.2.3 Rate Limiting

**Planned Implementation**:
- Per-client rate limits (e.g., 1000 requests/hour)
- Per-endpoint rate limits (e.g., 10 evaluations/second)
- Token bucket algorithm
- Redis-based distributed rate limiting

#### 8.2.4 Encryption

**Current**:
- TLS/HTTPS for data in transit
- PostgreSQL supports at-rest encryption

**Future**:
- Field-level encryption for sensitive attributes
- Encrypted backups
- Key rotation policies

#### 8.2.5 API Security Headers

**Planned Headers**:
- X-Content-Type-Options: nosniff
- X-Frame-Options: DENY
- X-XSS-Protection: 1; mode=block
- Strict-Transport-Security: max-age=31536000
- Content-Security-Policy: default-src 'self'

---

## 9. Performance Considerations

### 9.1 Database Indexing Strategy

**Current Indexes**:

```sql
-- Entities Table
CREATE INDEX idx_entities_parent_id ON entities(parent_entity_id);
CREATE INDEX idx_entities_hierarchy_level ON entities(hierarchy_level);
CREATE INDEX idx_entities_status ON entities(status);
CREATE INDEX idx_entities_code ON entities(entity_code);

-- Rules Table
CREATE INDEX idx_rules_applies_to_level ON rules(applies_to_level);
CREATE INDEX idx_rules_status ON rules(status);
CREATE INDEX idx_rules_effective_dates ON rules(effective_from, effective_to);
CREATE INDEX idx_rules_priority ON rules(priority);
CREATE INDEX idx_rules_code ON rules(rule_code);
```

**Query Performance**:
- Entity lookup by ID: O(log n) via primary key
- Entity lookup by code: O(log n) via unique index
- Hierarchy traversal: O(h) where h = depth (max 5)
- Rule lookup by level: O(log n) via index
- Rule filtering by effective dates: O(log n) via composite index

### 9.2 Caching Strategy

**Level 1: In-Memory Cache** (Future)
- Cache frequently accessed entities (Global, Regions)
- Cache frequently evaluated configurations
- TTL: 5 minutes
- Invalidation: On entity/rule update
- Technology: In-process map with LRU eviction

**Level 2: Distributed Cache** (Future)
- Cache evaluation results
- TTL: 1 hour
- Invalidation: On entity/rule update affecting hierarchy
- Technology: Redis
- Key pattern: `eval:{entity_id}:{hash(rules)}`

**Cache Hit Ratio Target**: > 80% for evaluation endpoints

### 9.3 Performance Metrics

**Target SLAs**:
- Entity CRUD operations: < 50ms (p95)
- Rule CRUD operations: < 50ms (p95)
- Configuration evaluation: < 100ms (p95)
- List operations (50 items): < 100ms (p95)

**Current Performance** (observed):
- Evaluation with 11 rules: ~45ms
- Entity creation: ~20ms
- Rule creation: ~25ms

### 9.4 Optimization Techniques

#### 9.4.1 Database Connection Pooling

**Configuration**:
- Max connections: 25
- Idle connections: 5
- Connection lifetime: 1 hour
- Connection timeout: 30 seconds

#### 9.4.2 Prepared Statement Caching

**Implementation**:
- PostgreSQL driver caches prepared statements
- Reuse for identical queries
- Reduces parsing overhead

#### 9.4.3 Batch Operations

**Future Enhancement**:
- Batch entity creation
- Batch rule evaluation
- Reduces round-trips to database

#### 9.4.4 Query Optimization

**Techniques**:
- Minimize SELECT * (only fetch needed columns)
- Use LIMIT for large result sets
- Avoid N+1 queries (use JOINs or batch fetches)
- EXPLAIN ANALYZE for slow queries

### 9.5 Scalability Considerations

#### 9.5.1 Horizontal Scaling

**Stateless API Servers**:
- Multiple instances behind load balancer
- No session state in servers
- All state in PostgreSQL and Redis (future)

**Load Balancing**:
- Round-robin or least-connections
- Health check endpoint: GET /health

#### 9.5.2 Database Scaling

**Read Replicas**:
- Route GET requests to read replicas
- Route POST/PUT/DELETE to primary
- Replication lag monitoring

**Partitioning** (if needed):
- Partition rules table by applies_to_level
- Partition audit_log by timestamp

#### 9.5.3 Asynchronous Processing

**Future Use Cases**:
- Bulk entity imports
- Scheduled rule activation
- Report generation
- Analytics computation

**Technology**: Message queue (RabbitMQ, Kafka)

---

## 10. Deployment Architecture

### 10.1 Development Environment

**Docker Compose Setup**:

```
┌─────────────────────────────────────────────────┐
│             Docker Compose Network              │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │       PostgreSQL Container                 │ │
│  │  - Port: 5432                              │ │
│  │  - Volume: postgres-data                   │ │
│  │  - Database: rulesengine                   │ │
│  │  - Init scripts: migrations/*.sql          │ │
│  └───────────────────────────────────────────┘ │
│                    │                            │
│                    │ TCP 5432                   │
│                    ▼                            │
│  ┌───────────────────────────────────────────┐ │
│  │       Go Backend Container                 │ │
│  │  - Port: 8080                              │ │
│  │  - Environment: DATABASE_URL               │ │
│  │  - Hot reload: air (dev mode)              │ │
│  └───────────────────────────────────────────┘ │
│                    │                            │
│                    │ HTTP 8080                  │
│                    ▼                            │
│  ┌───────────────────────────────────────────┐ │
│  │       React Frontend Container             │ │
│  │  - Port: 3000                              │ │
│  │  - Environment: REACT_APP_API_URL          │ │
│  │  - Dev server: npm run dev                 │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
└─────────────────────────────────────────────────┘
                    │
                    │ HTTP 3000
                    ▼
              ┌──────────┐
              │ Browser  │
              └──────────┘
```

**Configuration**:
- All services in same Docker network
- Volume mounts for local development
- Environment variables for configuration
- Health checks for service readiness

### 10.2 Production Architecture

**AWS Deployment** (Recommended):

```
                    Internet
                        │
                        │ HTTPS
                        ▼
          ┌─────────────────────────┐
          │    CloudFront CDN       │
          │  - Static assets (UI)   │
          │  - SSL termination      │
          └─────────────────────────┘
                        │
         ┌──────────────┴──────────────┐
         │                             │
         ▼                             ▼
┌─────────────────┐         ┌─────────────────┐
│   S3 Bucket     │         │  Application    │
│  - React Build  │         │  Load Balancer  │
└─────────────────┘         │  (ALB)          │
                            └─────────────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
                    ▼                ▼                ▼
          ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
          │   ECS/Fargate│  │   ECS/Fargate│  │   ECS/Fargate│
          │   Go Backend │  │   Go Backend │  │   Go Backend │
          │   Instance 1 │  │   Instance 2 │  │   Instance 3 │
          └──────────────┘  └──────────────┘  └──────────────┘
                    │                │                │
                    └────────────────┼────────────────┘
                                     │
                                     ▼
                         ┌─────────────────────┐
                         │   RDS PostgreSQL    │
                         │  - Multi-AZ         │
                         │  - Read Replicas    │
                         │  - Automated Backup │
                         └─────────────────────┘
                                     │
                                     ▼
                         ┌─────────────────────┐
                         │   ElastiCache       │
                         │   (Redis)           │
                         │  - Configuration    │
                         │    cache            │
                         └─────────────────────┘
```

**Components**:
- **CloudFront**: CDN for frontend static assets
- **S3**: Static file storage for React build
- **ALB**: Application load balancer for API
- **ECS/Fargate**: Serverless container orchestration
- **RDS PostgreSQL**: Managed database with high availability
- **ElastiCache Redis**: Distributed cache for evaluations
- **CloudWatch**: Logging and monitoring
- **Secrets Manager**: Secure credential storage

### 10.3 CI/CD Pipeline

**GitHub Actions Workflow**:

```
┌─────────────┐
│  Git Push   │
└──────┬──────┘
       │
       ▼
┌────────────────────────────────┐
│  GitHub Actions Trigger        │
└────────────────────────────────┘
       │
       ├──────────────┬──────────────┐
       │              │              │
       ▼              ▼              ▼
┌──────────┐   ┌──────────┐   ┌──────────┐
│  Lint    │   │  Test    │   │  Build   │
│  - Go    │   │  - Unit  │   │  - Docker│
│  - React │   │  - Integ │   │  - Backend│
└──────────┘   └──────────┘   │  - Frontend│
                               └──────────┘
                                     │
                                     ▼
                        ┌─────────────────────┐
                        │  Security Scan      │
                        │  - Dependency check │
                        │  - SAST analysis    │
                        └─────────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────┐
                        │  Push to ECR        │
                        │  (Docker Registry)  │
                        └─────────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────┐
                        │  Deploy to ECS      │
                        │  - Staging (auto)   │
                        │  - Prod (approval)  │
                        └─────────────────────┘
                                     │
                                     ▼
                        ┌─────────────────────┐
                        │  Smoke Tests        │
                        │  - Health check     │
                        │  - API tests        │
                        └─────────────────────┘
```

### 10.4 Monitoring and Observability

**Metrics** (CloudWatch/Prometheus):
- Request rate (requests/second)
- Error rate (errors/second)
- Latency (p50, p95, p99)
- Database connection pool usage
- Cache hit ratio
- Active rules count
- Evaluation time distribution

**Logs** (CloudWatch Logs/ELK):
- Structured JSON logs
- Request ID correlation
- SQL query logs (with parameters)
- Error stack traces
- Audit trail

**Alerts**:
- Error rate > 1%
- p95 latency > 200ms
- Database connection pool > 80%
- Disk usage > 80%
- CPU usage > 80%

**Dashboards**:
- API performance (latency, throughput, errors)
- Database performance (queries, connections, cache hit)
- Business metrics (entities created, rules created, evaluations)

---

## 11. Future Enhancements

### 11.1 Feature Roadmap

#### 11.1.1 Phase 1: Core Enhancements (Q1 2026)

**1. Audit Log Table**
- Dedicated audit_log table
- Track all entity and rule changes
- Support for compliance reporting
- Rollback capability

**2. Authentication & Authorization**
- JWT-based authentication
- Role-based access control (RBAC)
- API key support
- Permission model

**3. Enhanced Search**
- Full-text search on entity and rule fields
- GIN indexes for JSONB attributes
- Advanced filtering (date ranges, nested attributes)

**4. Rule Versioning**
- Version history for rules
- Compare versions
- Revert to previous version
- Effective version by date

#### 11.1.2 Phase 2: Performance & Scale (Q2 2026)

**1. Caching Layer**
- Redis integration
- Evaluation result caching
- Cache invalidation strategy
- Cache warming

**2. Batch Operations**
- Bulk entity import/export
- Bulk rule creation
- Batch evaluation
- CSV/JSON import

**3. Read Replicas**
- PostgreSQL read replicas
- Read/write splitting
- Replication lag monitoring

**4. Asynchronous Processing**
- Message queue (RabbitMQ/Kafka)
- Background jobs for heavy operations
- Scheduled tasks (rule activation/deactivation)

#### 11.1.3 Phase 3: Advanced Features (Q3 2026)

**1. Rule Testing Framework**
- Test suite for rules
- Coverage analysis
- Regression testing
- What-if analysis

**2. Configuration Diff Tool**
- Compare configurations between entities
- Highlight differences
- Explain why values differ (which rules)

**3. Rule Dependency Graph**
- Visualize rule relationships
- Identify conflicts
- Impact analysis (which entities affected)

**4. Analytics & Reporting**
- Configuration usage metrics
- Rule effectiveness analysis
- Entity distribution reports
- Compliance reports

#### 11.1.4 Phase 4: Enterprise Features (Q4 2026)

**1. Multi-Tenancy**
- Tenant isolation
- Per-tenant hierarchies
- Cross-tenant rules (global defaults)

**2. Workflow Approval**
- Rule approval process
- Multi-stage approval (draft → review → approved → active)
- Notification system

**3. Integration Hub**
- Webhooks (rule applied, entity created)
- Export to external systems
- Import from external sources
- API connectors

**4. Advanced UI**
- Visual rule builder (drag-and-drop)
- Hierarchy visualization (tree diagram)
- Configuration preview with diff
- Dashboard with metrics

### 11.2 Technical Debt and Improvements

**Code Quality**:
- Increase test coverage (target: 80%)
- Add integration tests
- Add end-to-end tests
- Performance benchmarks

**Documentation**:
- API documentation (OpenAPI/Swagger)
- User guides
- Video tutorials
- Architecture decision records (ADRs)

**Developer Experience**:
- CLI tool for common operations
- Code generation from schema
- Developer sandbox environment
- Local development improvements

**Operational Excellence**:
- Disaster recovery plan
- Backup and restore procedures
- Runbook for common issues
- SLA definitions and monitoring

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Entity** | A node in the organizational hierarchy (Global, Region, Country, City, Customer) |
| **Rule** | A condition-action pair that defines configuration based on entity attributes |
| **Hierarchy** | Five-level tree structure representing organizational relationships |
| **Condition** | Boolean expression determining when a rule applies |
| **Output Config** | JSON configuration produced by a rule when conditions match |
| **Priority** | Integer determining conflict resolution order (higher = later = wins) |
| **Composition** | Process of merging multiple rule outputs into single configuration |
| **Evaluation** | Process of determining effective configuration for an entity |
| **Resolution Path** | Ancestor chain showing which entities contributed to final configuration |
| **Effective Dates** | Time window during which a rule is active |
| **Applies To Level** | Hierarchy level(s) where a rule can be applied |
| **Deep Merge** | Recursive merging of nested JSON objects |

## Appendix B: References

**Technologies**:
- [Go Programming Language](https://golang.org/)
- [React](https://reactjs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [Gorilla Mux](https://github.com/gorilla/mux)
- [Docker](https://www.docker.com/)

**Design Patterns**:
- Repository Pattern
- Service Layer Pattern
- Strategy Pattern (Condition Evaluators)
- Composite Pattern (Hierarchy)
- Chain of Responsibility (Middleware)

**Standards**:
- REST API Design
- JSON:API Specification
- RFC 4122 (UUID)
- RFC 7231 (HTTP Semantics)

---

**END OF DOCUMENT**
