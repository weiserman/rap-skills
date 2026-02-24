---
name: rap-generator
description: "Generate a complete unmanaged SAP RAP Business Object stack from requirements on ABAP Cloud/BTP. Creates all artifacts: database table, CDS view entities, unmanaged behavior definition (BDEF) with handler and saver classes, service definition, and service binding. Use this skill for brownfield RAP on BTP — wrapping existing released BAPIs/APIs behind a RAP facade with full developer control over transactional buffer and persistence. Trigger on: 'create an unmanaged RAP BO', 'wrap a BAPI in RAP', 'unmanaged implementation', 'BAPI facade', 'RAP wrapper for BAPI', 'brownfield RAP', 'unmanaged BO'. This skill targets unmanaged implementation on ABAP Cloud/BTP with strict(2) mode."
---

# RAP Unmanaged Business Object Generator

This skill generates a complete **unmanaged** RAP Business Object stack on ABAP Cloud/BTP. Unlike managed BOs where the framework handles persistence, unmanaged BOs give the developer full control over the transactional buffer, locking, numbering, and persistence (save) logic.

**Typical use case:** Wrapping released BAPIs or APIs behind a RAP facade to expose them as OData services for Fiori apps.

## When to Use

Use this skill when:
- The user wants to wrap an existing BAPI or API behind RAP
- The user needs full control over persistence logic
- The data source is NOT a simple custom table (e.g., BAPI, external API, legacy code)
- The user explicitly requests an **unmanaged** implementation type

If the user wants a greenfield BO with custom tables and framework-managed persistence, use the **managed** variant instead (`btp/managed`).

## Prerequisites

Before starting, verify connectivity:
1. Call `GetConnectionInfo` to confirm system connection
2. Call `GetFeatures` to check available capabilities
3. Confirm the target package exists (use `GetPackage`) or create one with `CreatePackage`

## Key Differences from Managed

| Aspect | Managed | Unmanaged (this skill) |
|--------|---------|----------------------|
| BDEF header | `managed implementation in class ...` | `unmanaged implementation in class ...` |
| Transactional buffer | Framework-managed | Developer-managed (internal table buffer) |
| CRUD handlers | Only validations/determinations/actions | Must implement `create`, `update`, `delete`, `read` |
| Saver class | Not needed (framework persists) | Required — `finalize`, `check_before_save`, `save`, `cleanup` |
| Numbering | `numbering : managed` (framework assigns UUIDs) | `early numbering` or `late numbering` (developer assigns) |
| Locking | Framework handles | Developer implements `lock` handler |
| Draft | Easy (`with draft`) | Possible but significantly more complex |
| Persistence | Framework does INSERT/UPDATE/DELETE | Developer does DB operations or BAPI calls in saver |

## Workflow Overview

1. **Database Tables** → persistent storage (may already exist for brownfield)
2. **CDS View Entities** → data model (root + children)
3. **Behavior Definition** → unmanaged transactional behavior
4. **Behavior Implementation** → handler class (buffer mgmt) + saver class (persistence)
5. **Service Definition** → expose entities
6. **Service Binding** → bind to OData protocol (manual step in ADT)

## Step 1: Gather Requirements

Ask the user for:
- **Business object name** (e.g., "Classification", "Material", "SalesOrder")
- **Namespace or prefix** — This is CRITICAL. Confirm whether the user is using:
  - A **registered SAP namespace** (e.g., `/ABU/`, `/DMO/`, `/MYCORP/`) — enclosed in forward slashes
  - A **customer prefix** (e.g., `Z`, `Y`, `ZMY_`)
  - If not specified, **always ask before generating** — never assume `Z` prefix
- **Data source**: What is the underlying persistence?
  - Custom database table (brownfield table already exists?)
  - Released BAPI (which BAPI? what are the parameters?)
  - Released API class
- **Entity structure**: Root entity fields, any child entities?
- **Numbering strategy**:
  - **Early numbering** — developer assigns keys in the `create` handler (recommended for BAPI wrappers where BAPI returns the key)
  - **Late numbering** — developer assigns keys in `adjust_numbers` saver method (when key is only known at save time)
- **Package**: Target package name
- **Draft support**: Usually NOT used with unmanaged (add significant complexity). Confirm with user.
- **Locking**: What lock object to use? Or implement custom locking?

## Step 2: Determine Namespace & Naming Conventions

### IMPORTANT: Namespace vs. Prefix Detection

Before generating ANY artifact names, you MUST confirm the namespace/prefix with the user.

**Pattern A — Registered SAP Namespace** (e.g., `/ABU/`, `/DMO/`, `/MYCORP/`):
- ALL artifact names start with the namespace
- Example: `/ABU/TRAVEL`, `/ABU/R_TRAVEL`, `/ABU/BP_R_TRAVEL`

**Pattern B — Customer Prefix** (e.g., `Z`, `Y`, `ZMY_`):
- Standard Z/Y prefix for customer objects
- Example: `ZTRAVEL`, `ZR_TRAVEL`, `ZBP_R_TRAVEL`

### Naming Table

| Artifact | Namespace Pattern | Namespace Example (`/ABU/`) | Z-Prefix Example |
|----------|-------------------|----------------------------|------------------|
| Database table | `/NS/[ENTITY]` | `/ABU/TRAVEL` | `ZTRAVEL` |
| CDS root view entity | `/NS/R_[ENTITY]` | `/ABU/R_TRAVEL` | `ZR_TRAVEL` |
| CDS child view entity | `/NS/R_[CHILD]` | `/ABU/R_BOOKING` | `ZR_BOOKING` |
| CDS projection (root) | `/NS/C_[ENTITY]` | `/ABU/C_TRAVEL` | `ZC_TRAVEL` |
| CDS projection (child) | `/NS/C_[CHILD]` | `/ABU/C_BOOKING` | `ZC_BOOKING` |
| Behavior definition | Same as root CDS | `/ABU/R_TRAVEL` | `ZR_TRAVEL` |
| Behavior pool | `/NS/BP_R_[ENTITY]` | `/ABU/BP_R_TRAVEL` | `ZBP_R_TRAVEL` |
| Service definition | `/NS/UI_[ENTITY]` | `/ABU/UI_TRAVEL` | `ZUI_TRAVEL` |
| Service binding | `/NS/UI_[ENTITY]_O4` | `/ABU/UI_TRAVEL_O4` | `ZUI_TRAVEL_O4` |

## Step 3: Create Database Tables

For unmanaged BOs, the database table may **already exist** (brownfield). If wrapping BAPIs, the BAPI handles persistence — you may still need a table for the transactional buffer, or you can use an in-memory buffer (internal tables in the handler class).

If creating new tables, use `CreateTable`. The table structure for unmanaged is similar to managed, but:
- **No managed numbering** — keys can be business keys (e.g., NUMC) rather than UUIDs
- **Admin fields** are still recommended for etag support

**Root entity table pattern:**
```json
{
  "name": "ZCLASSIFICATION",
  "description": "Classification root entity",
  "fields": "[
    {\"name\": \"CLASS_ID\", \"type\": \"NUMC10\", \"key\": true},
    {\"name\": \"CLASS_TYPE\", \"type\": \"CHAR2\"},
    {\"name\": \"DESCRIPTION\", \"type\": \"CHAR256\"},
    {\"name\": \"STATUS\", \"type\": \"CHAR1\"},
    {\"name\": \"CREATED_BY\", \"type\": \"CHAR12\"},
    {\"name\": \"CREATED_AT\", \"type\": \"TIMESTAMPL\"},
    {\"name\": \"LOCAL_LAST_CHANGED_BY\", \"type\": \"CHAR12\"},
    {\"name\": \"LOCAL_LAST_CHANGED_AT\", \"type\": \"TIMESTAMPL\"},
    {\"name\": \"LAST_CHANGED_AT\", \"type\": \"TIMESTAMPL\"}
  ]",
  "package": "$TMP"
}
```

Note: For BAPI wrappers, you typically do NOT create a database table — the BAPI itself manages persistence. Your transactional buffer is an internal table in the handler class.

## Step 4: Create CDS View Entities

CDS views are largely the same as managed. Use `WriteSource` with `object_type: "DDLS"`.

**Root CDS view entity:**
```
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

**Key difference from managed:** The key field is a business key (e.g., `ClassID` of type NUMC) rather than a UUID. This is typical for unmanaged BOs wrapping legacy data.

## Step 5: Create Behavior Definition

Use `WriteSource` with `object_type: "BDEF"`.

**Unmanaged BDEF pattern (with early numbering):**
```
unmanaged implementation in class ZBP_R_CLASSIFICATION unique;
strict ( 2 );

define behavior for ZR_CLASSIFICATION alias Classification
persistent table zclassification
etag master LocalLastChangedAt
lock master
authorization master ( global )
early numbering

{
  field ( readonly )
    CreatedBy,
    CreatedAt,
    LocalLastChangedBy,
    LocalLastChangedAt,
    LastChangedAt;

  field ( readonly : update )
    ClassID;

  field ( mandatory )
    ClassType,
    Description;

  create;
  update;
  delete;

  association _Characteristic { create; }

  mapping for zclassification corresponding
  {
    ClassID = class_id;
    ClassType = class_type;
    Description = description;
    Status = status;
    CreatedBy = created_by;
    CreatedAt = created_at;
    LocalLastChangedBy = local_last_changed_by;
    LocalLastChangedAt = local_last_changed_at;
    LastChangedAt = last_changed_at;
  }
}

define behavior for ZR_CLASSCHAR alias Characteristic
persistent table zclasschar
etag master LocalLastChangedAt
lock dependent by _Classification
authorization dependent by _Classification
early numbering

{
  field ( readonly )
    ClassID;

  field ( readonly : update )
    CharID;

  update;
  delete;

  association _Classification;

  mapping for zclasschar corresponding
  {
    ClassID = class_id;
    CharID = char_id;
  }
}
```

**Key BDEF decisions for unmanaged:**
- Use `unmanaged implementation in class ...` — developer handles everything
- Use `strict ( 2 )` — still required for ABAP Cloud
- Use `early numbering` — developer assigns keys in the CREATE handler
- Use `late numbering` — developer assigns keys in `adjust_numbers` saver method (use when key comes from BAPI call at save time)
- **No `with draft`** — draft adds major complexity to unmanaged; only add if explicitly required
- **No `numbering : managed`** — framework does not assign keys
- Root entity gets `lock master` — developer must implement the `lock` handler method
- `mapping for ... corresponding` is still used for DB table mapping
- If wrapping a BAPI (no persistent table), you can omit `persistent table` and `mapping` — but then you must handle all persistence in the saver class

## Step 6: Create Behavior Implementation

This is where unmanaged differs dramatically from managed. The behavior pool needs:
1. **Handler class** — manages the transactional buffer + implements CRUD + lock
2. **Saver class** — persists data from buffer to database (or calls BAPI)

Use `WriteSource` with `object_type: "CLAS"`.

**Global class (behavior pool):**
```abap
CLASS zbp_r_classification DEFINITION PUBLIC ABSTRACT FINAL
  FOR BEHAVIOR OF zr_classification.
  PUBLIC SECTION.
    " Transactional buffer — shared between handler and saver
    CLASS-DATA: gt_buffer_create TYPE TABLE OF zclassification,
                gt_buffer_update TYPE TABLE OF zclassification,
                gt_buffer_delete TYPE TABLE OF zclassification.
ENDCLASS.

CLASS zbp_r_classification IMPLEMENTATION.
ENDCLASS.
```

**Handler class (CCIMP include — Local Types):**
```abap
CLASS lhc_Classification DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS create FOR MODIFY
      IMPORTING entities FOR CREATE Classification.
    METHODS update FOR MODIFY
      IMPORTING entities FOR UPDATE Classification.
    METHODS delete FOR MODIFY
      IMPORTING keys FOR DELETE Classification.
    METHODS read FOR READ
      IMPORTING keys FOR READ Classification RESULT result.
    METHODS lock FOR LOCK
      IMPORTING keys FOR LOCK Classification.
    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Classification RESULT result.
ENDCLASS.

CLASS lhc_Classification IMPLEMENTATION.

  METHOD create.
    " Assign keys (early numbering)
    DATA(lv_next_id) = '0000000000'.
    SELECT MAX( class_id ) FROM zclassification INTO @DATA(lv_max_id).
    lv_next_id = lv_max_id.

    LOOP AT entities ASSIGNING FIELD-SYMBOL(<entity>).
      lv_next_id += 1.

      " Build buffer entry
      DATA(ls_buffer) = CORRESPONDING zclassification( <entity> MAPPING
        class_id = ClassID
        class_type = ClassType
        description = Description
        status = Status
      ).
      ls_buffer-class_id = lv_next_id.
      ls_buffer-created_by = cl_abap_context_info=>get_user_technical_name( ).
      ls_buffer-created_at = cl_abap_context_info=>get_system_date( ).
      ls_buffer-local_last_changed_by = cl_abap_context_info=>get_user_technical_name( ).
      ls_buffer-local_last_changed_at = cl_abap_context_info=>get_system_date( ).
      ls_buffer-last_changed_at = cl_abap_context_info=>get_system_date( ).

      " Add to create buffer
      APPEND ls_buffer TO zbp_r_classification=>gt_buffer_create.

      " Return mapped keys
      APPEND VALUE #(
        %cid      = <entity>-%cid
        ClassID   = lv_next_id
      ) TO mapped-classification.
    ENDLOOP.
  ENDMETHOD.

  METHOD update.
    LOOP AT entities ASSIGNING FIELD-SYMBOL(<entity>).
      " Read current state from DB or buffer
      DATA(ls_buffer) = VALUE zclassification( ).

      " Check create buffer first
      READ TABLE zbp_r_classification=>gt_buffer_create
        WITH KEY class_id = <entity>-ClassID
        INTO ls_buffer.
      IF sy-subrc <> 0.
        " Read from DB
        SELECT SINGLE * FROM zclassification
          WHERE class_id = @<entity>-ClassID
          INTO @ls_buffer.
      ENDIF.

      " Apply changes (respect %control flags)
      IF <entity>-%control-ClassType = if_abap_behv=>mk-on.
        ls_buffer-class_type = <entity>-ClassType.
      ENDIF.
      IF <entity>-%control-Description = if_abap_behv=>mk-on.
        ls_buffer-description = <entity>-Description.
      ENDIF.
      IF <entity>-%control-Status = if_abap_behv=>mk-on.
        ls_buffer-status = <entity>-Status.
      ENDIF.

      ls_buffer-local_last_changed_by = cl_abap_context_info=>get_user_technical_name( ).
      ls_buffer-local_last_changed_at = cl_abap_context_info=>get_system_date( ).
      ls_buffer-last_changed_at = cl_abap_context_info=>get_system_date( ).

      " Add to update buffer
      APPEND ls_buffer TO zbp_r_classification=>gt_buffer_update.
    ENDLOOP.
  ENDMETHOD.

  METHOD delete.
    LOOP AT keys ASSIGNING FIELD-SYMBOL(<key>).
      APPEND VALUE zclassification( class_id = <key>-ClassID )
        TO zbp_r_classification=>gt_buffer_delete.
    ENDLOOP.
  ENDMETHOD.

  METHOD read.
    LOOP AT keys ASSIGNING FIELD-SYMBOL(<key>).
      " Check buffer first, then DB
      DATA(ls_data) = VALUE zclassification( ).
      READ TABLE zbp_r_classification=>gt_buffer_create
        WITH KEY class_id = <key>-ClassID INTO ls_data.
      IF sy-subrc <> 0.
        SELECT SINGLE * FROM zclassification
          WHERE class_id = @<key>-ClassID INTO @ls_data.
      ENDIF.

      IF sy-subrc = 0.
        APPEND CORRESPONDING #( ls_data MAPPING
          ClassID = class_id
          ClassType = class_type
          Description = description
          Status = status
          CreatedBy = created_by
          CreatedAt = created_at
          LocalLastChangedBy = local_last_changed_by
          LocalLastChangedAt = local_last_changed_at
          LastChangedAt = last_changed_at
        ) TO result.
      ELSE.
        APPEND VALUE #( %tky = <key>-%tky %fail-cause = if_abap_behv=>cause-not_found )
          TO failed-classification.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD lock.
    " Implement locking — use a lock object or released API
    " For BTP, consider using cl_abap_lock_object_factory
    " or manage locks via your own lock table
    LOOP AT keys ASSIGNING FIELD-SYMBOL(<key>).
      " Example: Enqueue lock (simplified)
      " TRY.
      "   cl_abap_lock_object_factory=>get_instance(
      "     iv_name = 'E_ZCLASSIFICATION'
      "   )->enqueue(
      "     it_table_mode = VALUE #( ( table_name = 'ZCLASSIFICATION' ) )
      "     it_parameter  = VALUE #( ( name = 'CLASS_ID' value = <key>-ClassID ) )
      "   ).
      " CATCH cx_abap_foreign_lock cx_abap_lock_failure.
      "   APPEND VALUE #( %tky = <key>-%tky ) TO failed-classification.
      "   APPEND VALUE #( %tky = <key>-%tky
      "     %msg = new_message_with_text( severity = if_abap_behv_message=>severity-error
      "                                   text = 'Object is locked by another user' )
      "   ) TO reported-classification.
      " ENDTRY.
    ENDLOOP.
  ENDMETHOD.

  METHOD get_global_authorizations.
    result = VALUE #( %create = if_abap_behv=>auth-allowed
                      %update = if_abap_behv=>auth-allowed
                      %delete = if_abap_behv=>auth-allowed ).
  ENDMETHOD.

ENDCLASS.
```

**Saver class (also in CCIMP include):**
```abap
CLASS lsc_Classification DEFINITION INHERITING FROM cl_abap_behavior_saver.
  PROTECTED SECTION.
    METHODS finalize REDEFINITION.
    METHODS check_before_save REDEFINITION.
    METHODS save REDEFINITION.
    METHODS cleanup REDEFINITION.
    METHODS cleanup_finalize REDEFINITION.
ENDCLASS.

CLASS lsc_Classification IMPLEMENTATION.

  METHOD finalize.
    " Final calculations before save
    " Run any cross-BO consistency checks here
  ENDMETHOD.

  METHOD check_before_save.
    " Last check before committing — set raised_exception = abap_true to prevent save
  ENDMETHOD.

  METHOD save.
    " === PERSIST DATA TO DATABASE ===
    " This is where you write to DB tables or call BAPIs

    " Process creates
    IF zbp_r_classification=>gt_buffer_create IS NOT INITIAL.
      INSERT zclassification FROM TABLE @zbp_r_classification=>gt_buffer_create.
    ENDIF.

    " Process updates
    LOOP AT zbp_r_classification=>gt_buffer_update INTO DATA(ls_update).
      UPDATE zclassification FROM @ls_update.
    ENDLOOP.

    " Process deletes
    LOOP AT zbp_r_classification=>gt_buffer_delete INTO DATA(ls_delete).
      DELETE FROM zclassification WHERE class_id = @ls_delete-class_id.
    ENDLOOP.
  ENDMETHOD.

  METHOD cleanup.
    " Clear transactional buffer after successful save
    CLEAR: zbp_r_classification=>gt_buffer_create,
           zbp_r_classification=>gt_buffer_update,
           zbp_r_classification=>gt_buffer_delete.
  ENDMETHOD.

  METHOD cleanup_finalize.
    " Clear buffer if finalize or check_before_save failed
    CLEAR: zbp_r_classification=>gt_buffer_create,
           zbp_r_classification=>gt_buffer_update,
           zbp_r_classification=>gt_buffer_delete.
  ENDMETHOD.

ENDCLASS.
```

### BAPI Wrapper Variant

If wrapping a BAPI instead of direct DB access, the saver `save` method calls the BAPI:

```abap
METHOD save.
  " Process creates — call BAPI
  LOOP AT zbp_r_classification=>gt_buffer_create INTO DATA(ls_create).
    " Map buffer to BAPI parameters
    " CALL FUNCTION 'BAPI_CLASSIFICATION_CREATE'  (released wrapper)
    " Handle BAPI return messages
  ENDLOOP.

  " Process updates
  LOOP AT zbp_r_classification=>gt_buffer_update INTO DATA(ls_update).
    " CALL FUNCTION 'BAPI_CLASSIFICATION_CHANGE'
  ENDLOOP.

  " Process deletes
  LOOP AT zbp_r_classification=>gt_buffer_delete INTO DATA(ls_delete).
    " CALL FUNCTION 'BAPI_CLASSIFICATION_DELETE'
  ENDLOOP.
ENDMETHOD.
```

**IMPORTANT for ABAP Cloud:** Only **released** BAPIs/function modules can be called. Use `SearchObject` to check if the BAPI has a C1 release contract. If not, you may need to use a released API class instead.

## Step 7: Create Service Definition

Same as managed — use `WriteSource` with `object_type: "SRVD"`.

```
@EndUserText.label: 'Classification Service Definition'
define service ZUI_CLASSIFICATION {
  expose ZR_CLASSIFICATION as Classification;
  expose ZR_CLASSCHAR as Characteristic;
}
```

## Step 8: Activate All

Use `ActivatePackage` or activate individually in dependency order:
1. Database tables
2. CDS view entities (parent before child)
3. Behavior definition
4. Behavior implementation class
5. Service definition

## Step 9: Verify

After activation:
1. Use `SyntaxCheck` on each artifact
2. Use `RunATCCheck` on the behavior class
3. Inform the user that the **Service Binding** must be created manually in ADT
4. Provide the user with a summary of all created objects

## Post-Generation Guidance

After generating the base stack, suggest next steps:
- Add **validations** and **determinations** (see `rap-behavior` skill)
- Add **CDS annotations** for Fiori UI (see `rap-cds` skill)
- Create **ABAP Unit tests** — unmanaged testing requires buffer mocking (see `rap-testing` skill)
- Create the **Service Binding** in ADT and preview the Fiori app
- Add **CDS metadata extensions** for UI layout
- Consider adding **late numbering** if keys are only available at save time

## Error Handling

Common issues during unmanaged BO generation:
- **Buffer inconsistency**: Ensure create/update/delete buffers don't overlap — check create buffer before reading DB in update handler
- **Lock handling**: Missing lock implementation causes concurrent edit issues
- **Saver sequence**: `finalize` → `check_before_save` → `save` → `cleanup`. If any step fails, `cleanup_finalize` is called instead of `cleanup`
- **%control flags**: In `update` handler, always check `%control` flags before overwriting field values
- **BAPI return messages**: Map BAPI `RETURN` table entries to RAP `reported` parameter using `new_message_with_text()`
- **Released API check**: On ABAP Cloud, only released objects can be used — verify with `SearchObject`
