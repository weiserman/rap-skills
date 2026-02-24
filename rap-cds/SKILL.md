---
name: rap-cds
description: "CDS view entity development for unmanaged SAP RAP on ABAP Cloud/BTP. Covers creating and modifying CDS root view entities, child view entities, projection views, and metadata extensions with proper annotations for Fiori UI, search help, value help, and OData. Use this skill whenever the user wants to create or modify CDS views, add annotations, build data models, define associations/compositions, create projection views, or add metadata extensions. Trigger on: 'CDS view', 'annotations', 'data model', 'view entity', 'projection', 'metadata extension', '@UI', '@Search', 'value help', 'composition', 'association'."
---

# RAP CDS View Entity Development (Unmanaged)

This skill helps create and modify CDS view entities for **unmanaged** RAP Business Objects on ABAP Cloud/BTP, with proper annotations for Fiori Elements UI rendering.

## Key Difference from Managed CDS

CDS view entities for unmanaged BOs are **nearly identical** to managed BOs. The main differences are:

1. **Key fields** — Unmanaged BOs typically use **business keys** (NUMC, CHAR) rather than UUIDs, since the developer manages numbering
2. **No draft tables** — Unmanaged BOs typically don't use draft (if they do, draft tables are managed separately)
3. **`provider contract transactional_query`** — Still used on projections, works the same way
4. **Associations** — Same composition/association patterns apply

Everything else — annotations, projections, metadata extensions — is the same.

## Tools Used

- `GetSource` (object_type: "DDLS") — read existing CDS views
- `WriteSource` (object_type: "DDLS") — create/update CDS views
- `EditSource` — surgical edits to existing CDS views
- `Activate` — activate CDS objects
- `SyntaxCheck` — validate before activation
- `GetCDSDependencies` — understand CDS dependency trees
- `SearchObject` — find existing CDS entities

## CDS View Entity Types in RAP

RAP uses a layered CDS architecture (same as managed):

### 1. Interface View Entities (R-layer)
```sql
define root view entity ZR_CLASSIFICATION
  as select from zclassification
  composition [0..*] of ZR_CLASSCHAR as _Characteristic
{ ... }
```

### 2. Projection View Entities (C-layer)
```sql
define root view entity ZC_CLASSIFICATION
  provider contract transactional_query
  as projection on ZR_CLASSIFICATION
{ ... }
```

### 3. CDS Metadata Extensions
```sql
@Metadata.layer: #CONSUMER
annotate view ZC_CLASSIFICATION with
{ ... }
```

## Root View Entity Pattern (Unmanaged)

Note the **business key** instead of UUID:

```sql
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Classification - Root Entity'
define root view entity ZR_CLASSIFICATION
  as select from zclassification
  composition [0..*] of ZR_CLASSCHAR as _Characteristic
{
  key class_id             as ClassID,
      class_type           as ClassType,
      description          as Description,
      status               as Status,

      @Semantics.user.createdBy: true
      created_by           as CreatedBy,
      @Semantics.systemDateTime.createdAt: true
      created_at           as CreatedAt,
      @Semantics.user.localInstanceLastChangedBy: true
      local_last_changed_by as LocalLastChangedBy,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at as LocalLastChangedAt,
      @Semantics.systemDateTime.lastChangedAt: true
      last_changed_at      as LastChangedAt,

      _Characteristic
}
```

**Key differences from managed:**
- `key class_id as ClassID` — business key (NUMC/CHAR), not UUID
- Admin field annotations remain the same — the unmanaged handler fills these
- Composition pattern is identical

## Composition and Association Patterns

Same as managed — these are CDS features independent of implementation type:

### Root to Child (Composition)
```sql
composition [0..*] of ZR_CLASSCHAR as _Characteristic
```

### Child to Parent
```sql
association to parent ZR_CLASSIFICATION as _Classification
  on $projection.ClassID = _Classification.ClassID
```

### Cross-BO Associations
```sql
association [0..1] to I_Currency as _Currency
  on $projection.CurrencyCode = _Currency.Currency
```

### Cardinality
- `[0..1]` — zero or one
- `[1..1]` or `[1]` — exactly one
- `[0..*]` or `[*]` — zero or many
- `[1..*]` — one or many

## Essential Annotations

### Semantic Annotations (Interface Layer)

Same as managed — the unmanaged handler must populate these fields:

```sql
@Semantics.user.createdBy: true
created_by as CreatedBy,

@Semantics.systemDateTime.createdAt: true
created_at as CreatedAt,

@Semantics.user.localInstanceLastChangedBy: true
local_last_changed_by as LocalLastChangedBy,

@Semantics.systemDateTime.localInstanceLastChangedAt: true
local_last_changed_at as LocalLastChangedAt,

@Semantics.systemDateTime.lastChangedAt: true
last_changed_at as LastChangedAt,
```

**IMPORTANT for unmanaged:** In managed BOs, the framework auto-fills these. In unmanaged BOs, YOUR handler code must explicitly set `created_by`, `created_at`, etc. in the create/update handlers. The annotations still matter for etag and optimistic concurrency control.

### Amount and Quantity
```sql
@Semantics.amount.currencyCode: 'CurrencyCode'
total_price as TotalPrice,

@Semantics.quantity.unitOfMeasure: 'QuantityUnit'
quantity as Quantity,
```

### UI Annotations (Projection/Metadata Extension)

Identical to managed — see full reference below.

**Header info:**
```sql
@UI.headerInfo: {
  typeName: 'Classification',
  typeNamePlural: 'Classifications',
  title: { type: #STANDARD, value: 'ClassID' },
  description: { type: #STANDARD, value: 'Description' }
}
```

**List report and object page:**
```sql
@UI.lineItem: [{ position: 10 }]
@UI.identification: [{ position: 10 }]
@UI.selectionField: [{ position: 10 }]
ClassID,

@UI.lineItem: [{ position: 20, importance: #HIGH }]
@UI.identification: [{ position: 20 }]
ClassType,
```

**Facets:**
```sql
@UI.facet: [
  { id: 'GeneralInfo', type: #COLLECTION, label: 'General', position: 10 },
  { id: 'Details', parentId: 'GeneralInfo', type: #FIELDGROUP_REFERENCE,
    targetQualifier: 'Details', position: 10 },
  { id: 'Characteristics', type: #LINEITEM_REFERENCE, label: 'Characteristics',
    position: 20, targetElement: '_Characteristic' }
]
```

### Search Annotations
```sql
@Search.searchable: true

@Search.defaultSearchElement: true
@Search.fuzzinessThreshold: 0.7
Description,
```

### Value Help Annotations
```sql
@Consumption.valueHelpDefinition: [{
  entity: { name: 'I_Currency', element: 'Currency' }
}]
CurrencyCode,
```

## Projection View Pattern

```sql
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Classification - Projection'
@Search.searchable: true
@Metadata.allowExtensions: true

define root view entity ZC_CLASSIFICATION
  provider contract transactional_query
  as projection on ZR_CLASSIFICATION
{
  key ClassID,

      @Search.defaultSearchElement: true
      ClassType,

      @Search.defaultSearchElement: true
      Description,

      Status,

      CreatedBy,
      CreatedAt,
      LocalLastChangedBy,
      LocalLastChangedAt,
      LastChangedAt,

      _Characteristic : redirected to composition child ZC_CLASSCHAR
}
```

## Metadata Extension Pattern

```sql
@Metadata.layer: #CONSUMER
@UI.headerInfo: {
  typeName: 'Classification',
  typeNamePlural: 'Classifications',
  title: { type: #STANDARD, value: 'ClassID' },
  description: { type: #STANDARD, value: 'Description' }
}

annotate view ZC_CLASSIFICATION with
{
  @UI.facet: [
    { id: 'General', type: #COLLECTION, label: 'General Information', position: 10 },
    { id: 'Details', parentId: 'General', type: #FIELDGROUP_REFERENCE,
      targetQualifier: 'Details', position: 10 },
    { id: 'Chars', type: #LINEITEM_REFERENCE, label: 'Characteristics',
      position: 20, targetElement: '_Characteristic' }
  ]

  @UI.lineItem: [{ position: 10 }]
  @UI.selectionField: [{ position: 10 }]
  @UI.identification: [{ position: 10 }]
  ClassID;

  @UI.lineItem: [{ position: 20 }]
  @UI.fieldGroup: [{ qualifier: 'Details', position: 10 }]
  ClassType;

  @UI.lineItem: [{ position: 30, importance: #HIGH }]
  @UI.fieldGroup: [{ qualifier: 'Details', position: 20 }]
  Description;

  @UI.lineItem: [{ position: 40, criticality: 'StatusCriticality' }]
  @UI.selectionField: [{ position: 20 }]
  @UI.fieldGroup: [{ qualifier: 'Details', position: 30 }]
  Status;

  @UI.hidden: true
  CreatedBy;

  @UI.hidden: true
  CreatedAt;

  @UI.hidden: true
  LocalLastChangedBy;

  @UI.hidden: true
  LocalLastChangedAt;

  @UI.hidden: true
  LastChangedAt;
}
```

## Common Tasks

### Adding a new field to an existing CDS view
1. `GetSource` to read the current CDS DDL
2. `EditSource` to add the field in the select list
3. Update the BDEF mapping if needed (`EditSource` on BDEF)
4. Update the handler `create`, `update`, and `read` methods to handle the new field
5. `Activate` the CDS view, then the BDEF, then the class

### Adding an association
Same as managed — add association definition, expose in select list, redirect in projection.

## Validation Checklist

Before activating a CDS view, verify:
- All field aliases use CamelCase
- Semantic annotations on admin fields (handler must fill these)
- Compositions use `composition [cardinality] of ChildEntity`
- Parent associations use `association to parent ParentEntity`
- Currency/quantity reference fields point to exposed fields
- `@AccessControl.authorizationCheck` is specified
- Business key fields have appropriate types (not UUID unless specifically needed)
