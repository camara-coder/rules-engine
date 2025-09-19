# Client Configuration Implementation Example

## How the Generic System Handles Your Original Use Case

This demonstrates how the universal rule engine solves your client configuration problem using the generic, metadata-driven architecture.

## Step 1: Domain Bootstrap

### Initial Domain Configuration
```json
POST /api/v1/domains
{
  "domain_code": "CLIENT_CONFIG",
  "display_name": "Client Product Configuration",
  "description": "Hierarchical client configuration management",
  "configuration": {
    "default_hierarchy_depth": 3,
    "auto_inherit_attributes": true,
    "require_approval": false
  }
}
```

### Entity Type Definitions
```json
POST /api/v1/domains/{CLIENT_CONFIG_ID}/entity-types
[
  {
    "type_code": "CLIENT",
    "display_name": "Client Organization",
    "description": "Top-level client entities",
    "schema_definition": {
      "fields": [
        {
          "name": "client_name",
          "type": "string",
          "required": true,
          "unique": true,
          "validation": {"minLength": 2, "maxLength": 100}
        },
        {
          "name": "industry", 
          "type": "string",
          "enum": ["Technology", "Finance", "Healthcare", "Manufacturing", "Other"]
        },
        {
          "name": "annual_revenue",
          "type": "number",
          "min": 0
        },
        {
          "name": "status",
          "type": "string", 
          "enum": ["ACTIVE", "INACTIVE", "SUSPENDED"],
          "default": "ACTIVE"
        }
      ],
      "display_field": "client_name",
      "search_fields": ["client_name", "industry"]
    },
    "ui_configuration": {
      "form_layout": "grid",
      "icon": "business",
      "color": "#1976d2"
    },
    "allows_children": true,
    "child_types": ["SUBNAME"],
    "max_hierarchy_depth": 3
  },
  {
    "type_code": "SUBNAME",
    "display_name": "Client Division/Subname", 
    "description": "Sub-divisions within client organizations",
    "schema_definition": {
      "fields": [
        {
          "name": "subname",
          "type": "string", 
          "required": true,
          "validation": {"minLength": 1, "maxLength": 100}
        },
        {
          "name": "division_type",
          "type": "string",
          "enum": ["Geographic", "Business Unit", "Department", "Other"]
        },
        {
          "name": "manager_email",
          "type": "string",
          "format": "email"
        },
        {
          "name": "status",
          "type": "string",
          "enum": ["ACTIVE", "INACTIVE"],
          "default": "ACTIVE"
        }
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
    "description": "Individual entities within client divisions",
    "schema_definition": {
      "fields": [
        {
          "name": "entity_code",
          "type": "string",
          "required": true,
          "validation": {"pattern": "^[A-Z0-9]+$"}
        },
        {
          "name": "entity_type",
          "type": "string",
          "enum": ["System", "Application", "Service", "Resource"]
        },
        {
          "name": "description",
          "type": "string",
          "maxLength": 500
        },
        {
          "name": "status", 
          "type": "string",
          "enum": ["ACTIVE", "INACTIVE", "PENDING"],
          "default": "ACTIVE"
        }
      ],
      "display_field": "entity_code"
    },
    "parent_types": ["SUBNAME"]
  }
]
```

### Attribute Definitions
```json
POST /api/v1/domains/{CLIENT_CONFIG_ID}/attributes
[
  {
    "attribute_code": "PRODUCT_ID",
    "display_name": "Product ID",
    "description": "Assigned product identifier",
    "data_type": "string",
    "validation_rules": {
      "enum": ["Z1", "Z2", "Z3"],
      "required": true
    },
    "ui_component": "select",
    "ui_configuration": {
      "placeholder": "Select a product...",
      "searchable": true
    },
    "is_hierarchical": true,
    "is_configurable": true
  },
  {
    "attribute_code": "ENABLED_PAIRS",
    "display_name": "Enabled Product Pairs",
    "description": "List of enabled product pairs for this entity",
    "data_type": "json",
    "validation_rules": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["X1", "X2", "Y1", "Y2"]
      },
      "uniqueItems": true
    },
    "ui_component": "multiselect",
    "ui_configuration": {
      "options": [
        {"value": "X1", "label": "Pair X1 - Basic"},
        {"value": "X2", "label": "Pair X2 - Advanced"},
        {"value": "Y1", "label": "Pair Y1 - Standard"},
        {"value": "Y2", "label": "Pair Y2 - Premium"}
      ]
    },
    "is_hierarchical": true,
    "is_configurable": true
  },
  {
    "attribute_code": "CONFIGURATION_EFFECTIVE_DATE",
    "display_name": "Configuration Effective Date",
    "description": "When this configuration becomes effective",
    "data_type": "date",
    "ui_component": "date-picker",
    "is_configurable": true
  }
]
```

### Rule Type Definition
```json
POST /api/v1/domains/{CLIENT_CONFIG_ID}/rule-types
{
  "type_code": "PRODUCT_CONFIGURATION",
  "display_name": "Product Configuration Rule",
  "description": "Rules for configuring product assignments and pairs",
  "engine_type": "HIERARCHICAL",
  "execution_mode": "ON_DEMAND",
  "source_entity_types": ["CLIENT", "SUBNAME", "ENTITY"],
  "target_entity_types": ["CLIENT", "SUBNAME", "ENTITY"],
  "condition_schema": {
    "type": "object",
    "properties": {
      "entity_type_filter": {
        "type": "string",
        "enum": ["CLIENT", "SUBNAME", "ENTITY"]
      },
      "attribute_conditions": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "attribute_code": {"type": "string"},
            "operator": {"type": "string", "enum": ["equals", "not_equals", "contains", "in", "not_in"]},
            "value": {"type": ["string", "number", "array"]}
          }
        }
      },
      "hierarchy_conditions": {
        "type": "object",
        "properties": {
          "client_pattern": {"type": "string"},
          "subname_pattern": {"type": "string"},
          "entity_pattern": {"type": "string"}
        }
      }
    }
  },
  "action_schema": {
    "type": "object",
    "properties": {
      "set_attributes": {
        "type": "object",
        "properties": {
          "PRODUCT_ID": {"type": "string"},
          "ENABLED_PAIRS": {"type": "array", "items": {"type": "string"}},
          "CONFIGURATION_EFFECTIVE_DATE": {"type": "string", "format": "date"}
        }
      },
      "inherit_from_parent": {
        "type": "object",
        "properties": {
          "attributes": {"type": "array", "items": {"type": "string"}}
        }
      }
    }
  }
}
```

## Step 2: Create Client Hierarchy

### Create Client ABC
```json
POST /api/v1/entities
{
  "entity_type_id": "{CLIENT_TYPE_ID}",
  "entity_data": {
    "client_name": "ABC",
    "industry": "Technology",
    "annual_revenue": 50000000,
    "status": "ACTIVE"
  },
  "entity_code": "ABC",
  "display_name": "ABC Corporation"
}
```

### Create Subnames under ABC
```json
POST /api/v1/entities
{
  "entity_type_id": "{SUBNAME_TYPE_ID}",
  "parent_entity_id": "{ABC_ENTITY_ID}",
  "entity_data": {
    "subname": "ab",
    "division_type": "Business Unit",
    "manager_email": "manager.ab@abc-corp.com",
    "status": "ACTIVE"
  },
  "entity_code": "ab",
  "display_name": "AB Division"
}

POST /api/v1/entities
{
  "entity_type_id": "{SUBNAME_TYPE_ID}",
  "parent_entity_id": "{ABC_ENTITY_ID}",
  "entity_data": {
    "subname": "ac",
    "division_type": "Business Unit", 
    "manager_email": "manager.ac@abc-corp.com",
    "status": "ACTIVE"
  },
  "entity_code": "ac",
  "display_name": "AC Division"
}
```

### Create Entities under Subnames
```json
POST /api/v1/entities
{
  "entity_type_id": "{ENTITY_TYPE_ID}",
  "parent_entity_id": "{AB_SUBNAME_ID}",
  "entity_data": {
    "entity_code": "1",
    "entity_type": "System",
    "description": "Primary system entity",
    "status": "ACTIVE"
  },
  "entity_code": "1",
  "display_name": "Entity 1"
}

POST /api/v1/entities
{
  "entity_type_id": "{ENTITY_TYPE_ID}",
  "parent_entity_id": "{AB_SUBNAME_ID}",
  "entity_data": {
    "entity_code": "2",
    "entity_type": "Application",
    "description": "Secondary application entity", 
    "status": "ACTIVE"
  },
  "entity_code": "2",
  "display_name": "Entity 2"
}
```

## Step 3: Create Configuration Rules

### Client-Level Rule (ABC gets Product Z1 with pairs X1, X2)
```json
POST /api/v1/rules
{
  "rule_type_id": "{PRODUCT_CONFIG_RULE_TYPE_ID}",
  "rule_code": "ABC_CLIENT_Z1_CONFIG",
  "display_name": "ABC Client - Product Z1 Configuration",
  "description": "Default Z1 product configuration for all ABC entities",
  "target_criteria": {
    "entity_type": "ANY",
    "hierarchy_constraints": {
      "client_name": "ABC",
      "subname": "*",
      "entity_code": "*"
    },
    "attribute_filters": [
      {
        "attribute": "status",
        "operator": "equals", 
        "value": "ACTIVE"
      }
    ]
  },
  "conditions": [
    {
      "type": "always_true"
    }
  ],
  "actions": [
    {
      "type": "set_attributes",
      "attributes": {
        "PRODUCT_ID": "Z1",
        "ENABLED_PAIRS": ["X1", "X2"]
      }
    }
  ],
  "priority": 100,
  "status": "ACTIVE"
}
```

### Subname-Level Rule (AC division gets different pairs)
```json
POST /api/v1/rules
{
  "rule_type_id": "{PRODUCT_CONFIG_RULE_TYPE_ID}",
  "rule_code": "ABC_AC_Z1_OVERRIDE",
  "display_name": "ABC AC Division - Product Z1 Override",
  "description": "AC division gets Y1, Y2 pairs for Z1 product",
  "target_criteria": {
    "entity_type": "ANY",
    "hierarchy_constraints": {
      "client_name": "ABC",
      "subname": "ac",
      "entity_code": "*"
    }
  },
  "conditions": [
    {
      "type": "attribute_condition",
      "attribute": "PRODUCT_ID",
      "operator": "equals",
      "value": "Z1"
    }
  ],
  "actions": [
    {
      "type": "set_attributes",
      "attributes": {
        "ENABLED_PAIRS": ["Y1", "Y2"]
      }
    }
  ],
  "priority": 200,
  "status": "ACTIVE"
}
```

### Entity-Level Rule (Specific entity gets Product Z2)
```json
POST /api/v1/rules
{
  "rule_type_id": "{PRODUCT_CONFIG_RULE_TYPE_ID}",
  "rule_code": "ABC_AB_ENTITY_2_Z2",
  "display_name": "ABC AB Entity 2 - Product Z2 Assignment",
  "description": "Entity 2 in AB division gets Product Z2 with Y1 pair",
  "target_criteria": {
    "entity_type": "ENTITY",
    "hierarchy_constraints": {
      "client_name": "ABC",
      "subname": "ab", 
      "entity_code": "2"
    }
  },
  "conditions": [
    {
      "type": "always_true"
    }
  ],
  "actions": [
    {
      "type": "set_attributes",
      "attributes": {
        "PRODUCT_ID": "Z2",
        "ENABLED_PAIRS": ["Y1"]
      }
    }
  ],
  "priority": 300,
  "status": "ACTIVE"
}
```

## Step 4: Rule Resolution Examples

### Get Effective Configuration for Entity
```http
GET /api/v1/entities/{ABC_AB_ENTITY_1_ID}/effective-config

Response:
{
  "entity_id": "abc-ab-entity-1-uuid",
  "entity_path": ["ABC", "ab", "1"],
  "effective_configuration": {
    "PRODUCT_ID": "Z1",
    "ENABLED_PAIRS": ["X1", "X2"],
    "resolved_from": {
      "rule_id": "abc-client-z1-config-uuid",
      "rule_name": "ABC Client - Product Z1 Configuration",
      "hierarchy_level": "CLIENT",
      "specificity_rank": 3
    }
  }
}
```

```http
GET /api/v1/entities/{ABC_AC_ENTITY_1_ID}/effective-config

Response:
{
  "entity_id": "abc-ac-entity-1-uuid", 
  "entity_path": ["ABC", "ac", "1"],
  "effective_configuration": {
    "PRODUCT_ID": "Z1",
    "ENABLED_PAIRS": ["Y1", "Y2"],
    "resolved_from": {
      "rule_id": "abc-ac-z1-override-uuid",
      "rule_name": "ABC AC Division - Product Z1 Override", 
      "hierarchy_level": "SUBNAME",
      "specificity_rank": 2
    }
  }
}
```

```http
GET /api/v1/entities/{ABC_AB_ENTITY_2_ID}/effective-config

Response:
{
  "entity_id": "abc-ab-entity-2-uuid",
  "entity_path": ["ABC", "ab", "2"], 
  "effective_configuration": {
    "PRODUCT_ID": "Z2",
    "ENABLED_PAIRS": ["Y1"],
    "resolved_from": {
      "rule_id": "abc-ab-entity-2-z2-uuid",
      "rule_name": "ABC AB Entity 2 - Product Z2 Assignment",
      "hierarchy_level": "ENTITY", 
      "specificity_rank": 1
    }
  }
}
```

## Step 5: Bulk Operations

### Bulk Rule Update Example
```json
POST /api/v1/rules/bulk
{
  "operation": "update_multiple",
  "criteria": {
    "rule_codes": ["ABC_CLIENT_Z1_CONFIG"],
    "domain_id": "{CLIENT_CONFIG_DOMAIN_ID}"
  },
  "updates": {
    "actions": [
      {
        "type": "set_attributes", 
        "attributes": {
          "PRODUCT_ID": "Z1",
          "ENABLED_PAIRS": ["X1", "X2", "Y1"],
          "CONFIGURATION_EFFECTIVE_DATE": "2025-01-01"
        }
      }
    ]
  },
  "change_reason": "Added Y1 pair to default ABC configuration"
}
```

### Export Configuration Template
```http
GET /api/v1/domains/{CLIENT_CONFIG_DOMAIN_ID}/export

Response:
{
  "domain_metadata": {...},
  "entity_types": [...],
  "attributes": [...], 
  "rule_types": [...],
  "rules": [...],
  "sample_entities": [...]
}
```

## Key Benefits of Generic Approach

### ✅ **Same Data Structures Work for Any Domain**
- Client hierarchy = Employee org chart = Product catalog
- Rules work the same way regardless of entity types
- Attributes are reusable across domains

### ✅ **Configuration, Not Coding**
- Adding HR domain = JSON configuration, not new tables
- New rule types = metadata definitions, not new services
- UI automatically adapts to new entity types

### ✅ **Proven Scalability Pattern**
- Generic queries perform well with proper indexing
- Materialized views work for any domain structure
- Rule resolution algorithm is universal

### ✅ **Migration Simplicity**
- Your existing client data maps directly to entity_data JSON
- Rules translate to the new generic structure
- No data transformation needed

This approach solves your immediate client configuration problem while building a true universal rule engine platform that can handle any future business domain with the same architecture.