# MVP Universal Rule Engine - Generic Metadata-Driven Architecture

## MVP Philosophy: Build Once, Configure Many

**Core Principle**: Create a generic, metadata-driven rule engine where new use cases are **configured**, not **coded**.

**MVP Validation Goals:**
- ✅ Prove the universal rule engine concept works
- ✅ Solve the client configuration problem as the first use case
- ✅ Establish patterns for adding any hierarchical rule scenario
- ✅ Validate performance with generic, flexible data structures

## Technology Stack

### Backend Stack
```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
│  • REST API: Spring Boot 3.x (Java 17+)                   │
│  • Metadata Processing: Custom reflection-based engine     │
│  • Authentication: Spring Security + JWT                    │
│  • Validation: Dynamic validation engine                   │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│                    Universal Business Logic                │
│  • Generic Rule Engine: Metadata-driven evaluation         │
│  • Entity Management: Schema-less entity handling          │
│  • Rule Resolution: Universal hierarchy traversal          │
│  • Attribute System: Dynamic attribute management          │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│                    Data Access Layer                       │
│  • ORM: Spring Data JPA + Hibernate                        │
│  • Database: PostgreSQL 15+ with JSONB                     │
│  • Migrations: Flyway with metadata bootstrapping          │
└─────────────────────────────────────────────────────────────┘
```

### Frontend Stack
```
┌─────────────────────────────────────────────────────────────┐
│                    Dynamic UI Layer                        │
│  • Framework: React 18+ with TypeScript                    │
│  • Form Generation: Dynamic forms based on metadata        │
│  • UI Components: Material-UI with custom generic widgets  │
│  • State Management: React Query + Context API             │
└─────────────────────────────────────────────────────────────┘
```

## Universal Data Architecture

### Core Generic Schema

#### 1. **Domain & Entity Type Management**
```sql
-- Business domains (HR, Finance, Client Config, etc.)
CREATE TABLE domains (
    domain_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain_code VARCHAR(50) NOT NULL UNIQUE,
    display_name VARCHAR(200) NOT NULL,
    description TEXT,
    configuration JSONB, -- Domain-specific settings
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Generic entity types (Client, Employee, Invoice, Product, etc.)
CREATE TABLE entity_types (
    entity_type_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain_id UUID NOT NULL REFERENCES domains(domain_id),
    type_code VARCHAR(100) NOT NULL,
    display_name VARCHAR(200) NOT NULL,
    description TEXT,
    
    -- Flexible schema definition
    schema_definition JSONB NOT NULL, -- Field definitions, validations, constraints
    ui_configuration JSONB, -- Form layouts, display preferences
    business_rules JSONB, -- Type-specific business logic
    
    -- Hierarchy settings
    allows_children BOOLEAN DEFAULT false,
    parent_types JSONB, -- Array of allowed parent entity types
    child_types JSONB, -- Array of allowed child entity types
    max_hierarchy_depth INTEGER,
    
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(domain_id, type_code)
);

-- Example schema_definition for Client entity type:
-- {
--   "fields": [
--     {"name": "client_name", "type": "string", "required": true, "unique": true},
--     {"name": "industry", "type": "string", "enum": ["Tech", "Finance", "Healthcare"]},
--     {"name": "annual_revenue", "type": "number", "min": 0}
--   ],
--   "indexes": ["client_name", "industry"],
--   "display_field": "client_name"
-- }
```

#### 2. **Universal Entity System**
```sql
-- Generic entity instances (any business object)
CREATE TABLE entities (
    entity_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type_id UUID NOT NULL REFERENCES entity_types(entity_type_id),
    
    -- Flexible entity data
    entity_data JSONB NOT NULL, -- All business attributes stored as JSON
    entity_code VARCHAR(200), -- Human-readable identifier
    display_name VARCHAR(500), -- Computed display name
    
    -- Hierarchy support
    parent_entity_id UUID REFERENCES entities(entity_id),
    hierarchy_path TEXT[], -- Array like ['ROOT', 'CLIENT_ABC', 'DIVISION_XYZ']
    hierarchy_level INTEGER DEFAULT 0,
    
    -- Metadata
    external_references JSONB, -- Links to external systems
    tags JSONB, -- Flexible tagging system
    metadata JSONB, -- Additional system metadata
    
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Ensure hierarchy consistency
    CONSTRAINT chk_hierarchy_self_reference CHECK (entity_id != parent_entity_id)
);

-- Example entity_data for a Client:
-- {
--   "client_name": "ABC Corporation",
--   "industry": "Tech",
--   "annual_revenue": 50000000,
--   "contact_email": "admin@abc-corp.com"
-- }

-- Indexes for performance
CREATE INDEX idx_entities_type ON entities(entity_type_id);
CREATE INDEX idx_entities_parent ON entities(parent_entity_id);
CREATE INDEX idx_entities_hierarchy_path ON entities USING GIN(hierarchy_path);
CREATE INDEX idx_entities_code ON entities(entity_code);
CREATE GIN INDEX idx_entities_data ON entities USING GIN(entity_data);
```

#### 3. **Universal Attribute System**
```sql
-- Reusable attributes across domains (Product, Skill, Location, etc.)
CREATE TABLE attributes (
    attribute_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain_id UUID REFERENCES domains(domain_id),
    attribute_code VARCHAR(100) NOT NULL,
    display_name VARCHAR(200) NOT NULL,
    description TEXT,
    
    -- Attribute definition
    data_type VARCHAR(50) NOT NULL, -- 'string', 'number', 'boolean', 'date', 'json'
    validation_rules JSONB, -- Min/max, regex, enum values, etc.
    default_value JSONB,
    
    -- UI hints
    ui_component VARCHAR(50), -- 'text', 'select', 'multiselect', 'date-picker'
    ui_configuration JSONB,
    
    -- Relationships
    is_hierarchical BOOLEAN DEFAULT false, -- Can this attribute inherit from parent?
    is_configurable BOOLEAN DEFAULT true, -- Can this be used in rules?
    
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(domain_id, attribute_code)
);

-- Attribute values for entities
CREATE TABLE entity_attributes (
    entity_attribute_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_id UUID NOT NULL REFERENCES entities(entity_id),
    attribute_id UUID NOT NULL REFERENCES attributes(attribute_id),
    
    attribute_value JSONB NOT NULL,
    effective_from TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    effective_to TIMESTAMP,
    
    -- Source tracking
    source_rule_id UUID, -- If set by a rule
    is_inherited BOOLEAN DEFAULT false,
    inheritance_source_id UUID REFERENCES entities(entity_id),
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(entity_id, attribute_id, effective_from)
);

CREATE INDEX idx_entity_attributes_entity ON entity_attributes(entity_id);
CREATE INDEX idx_entity_attributes_attribute ON entity_attributes(attribute_id);
```

#### 4. **Universal Rule Framework**
```sql
-- Rule categories and types
CREATE TABLE rule_types (
    rule_type_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain_id UUID NOT NULL REFERENCES domains(domain_id),
    type_code VARCHAR(100) NOT NULL,
    display_name VARCHAR(200) NOT NULL,
    description TEXT,
    
    -- Rule behavior configuration
    engine_type VARCHAR(50) NOT NULL, -- 'HIERARCHICAL', 'CONDITIONAL', 'FORMULA', 'LOOKUP'
    execution_mode VARCHAR(50) DEFAULT 'ON_DEMAND', -- 'ON_DEMAND', 'SCHEDULED', 'EVENT_DRIVEN'
    
    -- Applicable entity types
    source_entity_types JSONB NOT NULL, -- Which entity types this rule can target
    target_entity_types JSONB, -- Which entity types this rule can affect
    
    -- Rule definition schema
    condition_schema JSONB, -- Schema for rule conditions
    action_schema JSONB, -- Schema for rule actions
    
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(domain_id, type_code)
);

-- Universal rule definitions
CREATE TABLE rules (
    rule_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_type_id UUID NOT NULL REFERENCES rule_types(rule_type_id),
    
    rule_code VARCHAR(200) NOT NULL,
    display_name VARCHAR(500) NOT NULL,
    description TEXT,
    
    -- Rule targeting (what entities this rule applies to)
    target_criteria JSONB NOT NULL, -- Flexible entity matching criteria
    
    -- Rule logic
    conditions JSONB NOT NULL, -- Array of condition objects
    actions JSONB NOT NULL, -- Array of action objects
    
    -- Rule metadata
    priority INTEGER DEFAULT 0,
    is_template BOOLEAN DEFAULT false,
    tags JSONB,
    
    -- Temporal aspects
    effective_from TIMESTAMP,
    effective_to TIMESTAMP,
    
    -- Status and audit
    status VARCHAR(20) DEFAULT 'DRAFT',
    created_by VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_by VARCHAR(100),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(rule_type_id, rule_code)
);

-- Example target_criteria for client configuration:
-- {
--   "entity_type": "CLIENT_ENTITY",
--   "hierarchy_constraints": {
--     "client_name": "ABC",
--     "subname": "*", 
--     "entity_code": "*"
--   },
--   "attribute_filters": [
--     {"attribute": "status", "operator": "equals", "value": "ACTIVE"}
--   ]
-- }

-- Example conditions and actions:
-- {
--   "conditions": [
--     {
--       "type": "entity_attribute",
--       "attribute": "product_id",
--       "operator": "equals",
--       "value": "Z1"
--     }
--   ],
--   "actions": [
--     {
--       "type": "set_attribute",
--       "attribute": "enabled_pairs",
--       "value": ["X1", "X2"]
--     }
--   ]
-- }
```

#### 5. **Rule Execution & Resolution**
```sql
-- Rule evaluation tracking
CREATE TABLE rule_evaluations (
    evaluation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rule_id UUID NOT NULL REFERENCES rules(rule_id),
    entity_id UUID NOT NULL REFERENCES entities(entity_id),
    
    -- Evaluation context
    evaluation_context JSONB, -- Input parameters, session data
    
    -- Results
    conditions_met BOOLEAN NOT NULL,
    actions_executed JSONB, -- What actions were performed
    result_data JSONB, -- Output data
    
    -- Performance tracking
    execution_time_ms INTEGER,
    
    -- Status
    status VARCHAR(20) DEFAULT 'SUCCESS', -- SUCCESS, FAILED, SKIPPED
    error_message TEXT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Computed effective configurations (materialized view)
CREATE MATERIALIZED VIEW effective_entity_configurations AS
WITH rule_matches AS (
    SELECT 
        e.entity_id,
        e.entity_type_id,
        e.entity_data,
        e.hierarchy_path,
        r.rule_id,
        r.rule_type_id,
        r.priority,
        r.actions,
        r.effective_from,
        r.effective_to,
        -- Calculate rule specificity based on target criteria specificity
        CASE 
            WHEN jsonb_path_exists(r.target_criteria, '$.hierarchy_constraints.entity_code ? (@ != "*")') THEN 1
            WHEN jsonb_path_exists(r.target_criteria, '$.hierarchy_constraints.subname ? (@ != "*")') THEN 2
            WHEN jsonb_path_exists(r.target_criteria, '$.hierarchy_constraints.client_name ? (@ != "*")') THEN 3
            ELSE 4
        END as specificity_rank,
        ROW_NUMBER() OVER (
            PARTITION BY e.entity_id, r.rule_type_id
            ORDER BY 
                CASE 
                    WHEN jsonb_path_exists(r.target_criteria, '$.hierarchy_constraints.entity_code ? (@ != "*")') THEN 1
                    WHEN jsonb_path_exists(r.target_criteria, '$.hierarchy_constraints.subname ? (@ != "*")') THEN 2
                    WHEN jsonb_path_exists(r.target_criteria, '$.hierarchy_constraints.client_name ? (@ != "*")') THEN 3
                    ELSE 4
                END,
                r.priority DESC,
                r.created_at DESC
        ) as resolution_rank
    FROM entities e
    JOIN rule_types rt ON rt.domain_id = (
        SELECT domain_id FROM entity_types et WHERE et.entity_type_id = e.entity_type_id
    )
    JOIN rules r ON r.rule_type_id = rt.rule_type_id
    WHERE 
        e.status = 'ACTIVE'
        AND r.status = 'ACTIVE'
        AND (r.effective_from IS NULL OR r.effective_from <= CURRENT_TIMESTAMP)
        AND (r.effective_to IS NULL OR r.effective_to > CURRENT_TIMESTAMP)
        -- Add dynamic target criteria matching here (would be computed in application)
)
SELECT 
    entity_id,
    entity_type_id,
    rule_id,
    rule_type_id,
    actions as effective_configuration,
    specificity_rank,
    priority
FROM rule_matches
WHERE resolution_rank = 1;

-- Performance indexes
CREATE INDEX idx_rule_evaluations_rule ON rule_evaluations(rule_id);
CREATE INDEX idx_rule_evaluations_entity ON rule_evaluations(entity_id);
CREATE INDEX idx_rule_evaluations_created ON rule_evaluations(created_at);
```

#### 6. **Audit & History**
```sql
-- Universal audit trail
CREATE TABLE audit_log (
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- What was changed
    table_name VARCHAR(100) NOT NULL,
    record_id UUID NOT NULL,
    operation VARCHAR(20) NOT NULL, -- INSERT, UPDATE, DELETE
    
    -- Change details
    old_values JSONB,
    new_values JSONB,
    changed_fields JSONB, -- Array of field names that changed
    
    -- Context
    change_reason TEXT,
    business_context JSONB, -- Additional business metadata
    
    -- Who and when
    changed_by VARCHAR(100),
    change_source VARCHAR(100), -- 'USER', 'SYSTEM', 'API', 'IMPORT'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_log_table_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
```

## Universal API Design

### Generic REST Endpoints

#### Domain & Entity Type Management
```
GET    /api/v1/domains                          # List all domains
POST   /api/v1/domains                          # Create domain
GET    /api/v1/domains/{domainId}               # Get domain details
PUT    /api/v1/domains/{domainId}               # Update domain

GET    /api/v1/domains/{domainId}/entity-types  # List entity types
POST   /api/v1/domains/{domainId}/entity-types  # Create entity type
GET    /api/v1/entity-types/{entityTypeId}      # Get entity type
PUT    /api/v1/entity-types/{entityTypeId}      # Update entity type
```

#### Universal Entity Management
```
GET    /api/v1/entities                         # List entities (with filters)
POST   /api/v1/entities                         # Create entity
GET    /api/v1/entities/{entityId}              # Get entity details
PUT    /api/v1/entities/{entityId}              # Update entity
DELETE /api/v1/entities/{entityId}              # Soft delete entity

GET    /api/v1/entities/{entityId}/children     # Get child entities
GET    /api/v1/entities/{entityId}/hierarchy    # Get full hierarchy tree
POST   /api/v1/entities/{entityId}/move         # Move entity in hierarchy

GET    /api/v1/entities/{entityId}/attributes   # Get entity attributes
PUT    /api/v1/entities/{entityId}/attributes   # Set entity attributes
```

#### Universal Attribute Management
```
GET    /api/v1/domains/{domainId}/attributes    # List available attributes
POST   /api/v1/domains/{domainId}/attributes    # Create attribute definition
GET    /api/v1/attributes/{attributeId}         # Get attribute definition
PUT    /api/v1/attributes/{attributeId}         # Update attribute definition
```

#### Universal Rule Management
```
GET    /api/v1/domains/{domainId}/rule-types    # List rule types
POST   /api/v1/domains/{domainId}/rule-types    # Create rule type
GET    /api/v1/rule-types/{ruleTypeId}          # Get rule type

GET    /api/v1/rules                            # List rules (with filters)
POST   /api/v1/rules                            # Create rule
GET    /api/v1/rules/{ruleId}                   # Get rule details
PUT    /api/v1/rules/{ruleId}                   # Update rule
DELETE /api/v1/rules/{ruleId}                   # Deactivate rule

POST   /api/v1/rules/bulk                       # Bulk rule operations
GET    /api/v1/rules/templates                  # Get rule templates
```

#### Universal Rule Resolution
```
GET    /api/v1/entities/{entityId}/effective-config           # Get effective config
POST   /api/v1/rules/evaluate                                 # Evaluate rules
POST   /api/v1/rules/preview                                  # Preview rule changes
GET    /api/v1/entities/{entityId}/rule-trace                 # Debug rule resolution
```

#### System Management
```
GET    /api/v1/audit                            # Query audit trail
POST   /api/v1/system/refresh-views             # Refresh materialized views
GET    /api/v1/system/health                    # System health
GET    /api/v1/system/metrics                   # System metrics
```

## Client Configuration as First Use Case

### Domain Bootstrap Configuration
```json
{
  "domain": {
    "domain_code": "CLIENT_CONFIG",
    "display_name": "Client Product Configuration",
    "description": "Hierarchical client configuration management"
  },
  "entity_types": [
    {
      "type_code": "CLIENT",
      "display_name": "Client",
      "schema_definition": {
        "fields": [
          {"name": "client_name", "type": "string", "required": true, "unique": true},
          {"name": "industry", "type": "string", "enum": ["Tech", "Finance", "Healthcare", "Manufacturing"]},
          {"name": "status", "type": "string", "enum": ["ACTIVE", "INACTIVE"], "default": "ACTIVE"}
        ],
        "display_field": "client_name"
      },
      "allows_children": true,
      "child_types": ["SUBNAME"]
    },
    {
      "type_code": "SUBNAME", 
      "display_name": "Client Subname",
      "schema_definition": {
        "fields": [
          {"name": "subname", "type": "string", "required": true},
          {"name": "division_type", "type": "string"},
          {"name": "status", "type": "string", "enum": ["ACTIVE", "INACTIVE"], "default": "ACTIVE"}
        ],
        "display_field": "subname"
      },
      "allows_children": true,
      "parent_types": ["CLIENT"],
      "child_types": ["ENTITY"]
    },
    {
      "type_code": "ENTITY",
      "display_name": "Client Entity", 
      "schema_definition": {
        "fields": [
          {"name": "entity_code", "type": "string", "required": true},
          {"name": "entity_type", "type": "string"},
          {"name": "status", "type": "string", "enum": ["ACTIVE", "INACTIVE"], "default": "ACTIVE"}
        ],
        "display_field": "entity_code"
      },
      "parent_types": ["SUBNAME"]
    }
  ],
  "attributes": [
    {
      "attribute_code": "PRODUCT_ID",
      "display_name": "Product ID",
      "data_type": "string",
      "validation_rules": {"enum": ["Z1", "Z2", "Z3"]},
      "is_configurable": true
    },
    {
      "attribute_code": "ENABLED_PAIRS",
      "display_name": "Enabled Product Pairs",
      "data_type": "json",
      "validation_rules": {"type": "array", "items": {"type": "string"}},
      "is_hierarchical": true,
      "is_configurable": true
    }
  ],
  "rule_types": [
    {
      "type_code": "PRODUCT_CONFIGURATION",
      "display_name": "Product Configuration Rule",
      "engine_type": "HIERARCHICAL",
      "source_entity_types": ["CLIENT", "SUBNAME", "ENTITY"],
      "condition_schema": {
        "type": "object",
        "properties": {
          "product_id": {"type": "string"},
          "entity_attributes": {"type": "object"}
        }
      },
      "action_schema": {
        "type": "object", 
        "properties": {
          "set_attributes": {
            "type": "object",
            "properties": {
              "ENABLED_PAIRS": {"type": "array", "items": {"type": "string"}}
            }
          }
        }
      }
    }
  ]
}
```

## Service Architecture

### Universal Service Design
```java
// Generic entity service (handles any entity type)
@Service
public class EntityService {
    public Entity createEntity(UUID entityTypeId, JsonNode entityData);
    public Entity updateEntity(UUID entityId, JsonNode updates);
    public List<Entity> findEntitiesByType(UUID entityTypeId, QueryCriteria criteria);
    public EntityHierarchy getEntityHierarchy(UUID entityId);
    public void moveEntity(UUID entityId, UUID newParentId);
}

// Generic rule engine service
@Service  
public class RuleEngineService {
    public RuleEvaluationResult evaluateRules(UUID entityId, EvaluationContext context);
    public List<Rule> findApplicableRules(UUID entityId, UUID ruleTypeId);
    public RulePreviewResult previewRuleChanges(Rule rule, List<UUID> affectedEntityIds);
    public void executeRule(UUID ruleId, UUID entityId, EvaluationContext context);
}

// Metadata management service
@Service
public class MetadataService {
    public EntityType createEntityType(UUID domainId, EntityTypeDefinition definition);
    public Attribute createAttribute(UUID domainId, AttributeDefinition definition);
    public RuleType createRuleType(UUID domainId, RuleTypeDefinition definition);
    public ValidationResult validateEntityData(UUID entityTypeId, JsonNode data);
}
```

## Success Metrics for Universal MVP

### Technical Validation
- **Generic Performance**: <50ms rule resolution for any domain structure
- **Schema Flexibility**: Create new entity types without code changes
- **Rule Portability**: Copy rules between different hierarchies
- **Data Integrity**: Maintain referential integrity in schema-less environment

### Business Validation  
- **Configuration Time**: Create client configuration domain in <1 day
- **Rule Creation**: Non-technical users can create rules via UI
- **Migration Success**: 100% of existing client data migrated to generic structure
- **Extensibility Proof**: Add second domain (e.g., HR org chart) in <1 week

This universal MVP proves that a single, flexible rule engine can handle multiple business domains while solving your immediate client configuration challenge.