---
name: rap-behavior
description: "Implement and enhance unmanaged RAP behavior definitions and behavior implementations on ABAP Cloud/BTP. Covers handler methods (create, update, delete, read, lock), saver class methods (finalize, check_before_save, save, cleanup, adjust_numbers), transactional buffer management, adding validations, determinations, actions, authorization, late numbering, and BAPI wrapper patterns. Use this skill whenever the user wants to add business logic to an unmanaged RAP BO, implement handler methods, create a saver class, manage the transactional buffer, implement locking, or wrap BAPIs. Trigger on: 'handler method', 'saver class', 'transactional buffer', 'unmanaged save', 'lock handler', 'create handler', 'BAPI wrapper', 'late numbering', 'early numbering', 'adjust_numbers', 'finalize', 'check_before_save', 'cleanup'."
---

# RAP Unmanaged Behavior Definition & Implementation

This skill helps you implement and enhance **unmanaged** RAP BOs on ABAP Cloud/BTP. In unmanaged BOs, the developer controls the transactional buffer, CRUD operations, locking, and persistence.

## Tools Used

- `GetSource` (object_type: "BDEF") — read behavior definitions
- `GetSource` (object_type: "CLAS") — read behavior implementation classes
- `WriteSource` / `EditSource` — modify BDEF and class source
- `SyntaxCheck` — validate changes
- `Activate` — activate objects
- `RunUnitTests` — verify behavior

## Architecture Overview

Unmanaged RAP has a richer class structure than managed:

1. **BDEF** (BDL syntax) — declares WHAT operations/features exist
2. **ABP global class** — may hold shared transactional buffer (class-data)
3. **Handler class** (CCIMP include) — implements ALL operations:
   - `create` — add instances to transactional buffer
   - `update` — modify instances in buffer
   - `delete` — mark instances for deletion in buffer
   - `read` — read from buffer (fallback to DB)
   - `lock` — implement pessimistic locking
   - Validations, determinations, actions — same as managed
4. **Saver class** (CCIMP include) — implements save sequence:
   - `finalize` — final calculations before save
   - `check_before_save` — last consistency check
   - `adjust_numbers` — assign final keys (late numbering only)
   - `save` — persist data (DB operations or BAPI calls)
   - `cleanup` — clear buffer after successful save
   - `cleanup_finalize` — clear buffer after failed finalize/check

## Transactional Buffer Patterns

The buffer is the core of unmanaged RAP. Two common patterns:

### Pattern A: Class-Data Buffer (Simple)

Buffer as static attributes on the global behavior pool class:

```abap
CLASS zbp_r_entity DEFINITION PUBLIC ABSTRACT FINAL
  FOR BEHAVIOR OF zr_entity.
  PUBLIC SECTION.
    TYPES: ty_buffer TYPE TABLE OF zentity WITH KEY entity_id.
    CLASS-DATA: gt_create TYPE ty_buffer,
                gt_update TYPE ty_buffer,
                gt_delete TYPE ty_buffer.
ENDCLASS.
```

### Pattern B: Singleton Buffer Manager (Complex)

For multi-entity BOs with cross-entity logic:

```abap
CLASS lcl_buffer DEFINITION.
  PUBLIC SECTION.
    CLASS-METHODS get_instance RETURNING VALUE(ro_instance) TYPE REF TO lcl_buffer.
    METHODS add_create IMPORTING is_data TYPE zentity.
    METHODS add_update IMPORTING is_data TYPE zentity.
    METHODS add_delete IMPORTING iv_key TYPE zentity-entity_id.
    METHODS get_data IMPORTING iv_key TYPE zentity-entity_id
                     RETURNING VALUE(rs_data) TYPE zentity
                     RAISING cx_rap_query_filter_error.
    METHODS clear.
  PRIVATE SECTION.
    CLASS-DATA go_instance TYPE REF TO lcl_buffer.
    DATA: mt_create TYPE TABLE OF zentity,
          mt_update TYPE TABLE OF zentity,
          mt_delete TYPE TABLE OF zentity.
ENDCLASS.
```

## Handler Methods

### CREATE Handler

The create handler must:
1. Assign keys (for early numbering)
2. Fill admin fields
3. Add to create buffer
4. Return mapped keys via `mapped` parameter

```abap
METHOD create.
  DATA(lv_max_id) = VALUE #( ).
  SELECT MAX( entity_id ) FROM zentity INTO @lv_max_id.

  LOOP AT entities ASSIGNING FIELD-SYMBOL(<entity>).
    lv_max_id += 1.

    DATA(ls_buffer) = VALUE zentity(
      entity_id   = lv_max_id
      field1      = <entity>-Field1
      field2      = <entity>-Field2
      created_by  = cl_abap_context_info=>get_user_technical_name( )
      created_at  = cl_abap_context_info=>get_system_date( )
      local_last_changed_by = cl_abap_context_info=>get_user_technical_name( )
      local_last_changed_at = cl_abap_context_info=>get_system_date( )
      last_changed_at       = cl_abap_context_info=>get_system_date( )
    ).

    APPEND ls_buffer TO zbp_r_entity=>gt_create.

    APPEND VALUE #(
      %cid     = <entity>-%cid
      EntityID = lv_max_id
    ) TO mapped-entity.
  ENDLOOP.
ENDMETHOD.
```

### UPDATE Handler

Must respect `%control` flags — only update fields the consumer actually changed:

```abap
METHOD update.
  LOOP AT entities ASSIGNING FIELD-SYMBOL(<entity>).
    " Get current state (buffer first, then DB)
    DATA(ls_current) = VALUE zentity( ).
    READ TABLE zbp_r_entity=>gt_create
      WITH KEY entity_id = <entity>-EntityID INTO ls_current.
    IF sy-subrc <> 0.
      SELECT SINGLE * FROM zentity
        WHERE entity_id = @<entity>-EntityID INTO @ls_current.
    ENDIF.

    " Apply only changed fields
    IF <entity>-%control-Field1 = if_abap_behv=>mk-on.
      ls_current-field1 = <entity>-Field1.
    ENDIF.
    IF <entity>-%control-Field2 = if_abap_behv=>mk-on.
      ls_current-field2 = <entity>-Field2.
    ENDIF.

    " Update admin fields
    ls_current-local_last_changed_by = cl_abap_context_info=>get_user_technical_name( ).
    ls_current-local_last_changed_at = cl_abap_context_info=>get_system_date( ).
    ls_current-last_changed_at       = cl_abap_context_info=>get_system_date( ).

    APPEND ls_current TO zbp_r_entity=>gt_update.
  ENDLOOP.
ENDMETHOD.
```

### DELETE Handler

```abap
METHOD delete.
  LOOP AT keys ASSIGNING FIELD-SYMBOL(<key>).
    APPEND VALUE zentity( entity_id = <key>-EntityID )
      TO zbp_r_entity=>gt_delete.
  ENDLOOP.
ENDMETHOD.
```

### READ Handler

Read must check the transactional buffer first, then fall back to the database:

```abap
METHOD read.
  LOOP AT keys ASSIGNING FIELD-SYMBOL(<key>).
    " Check if in delete buffer — if so, not found
    READ TABLE zbp_r_entity=>gt_delete
      WITH KEY entity_id = <key>-EntityID TRANSPORTING NO FIELDS.
    IF sy-subrc = 0.
      APPEND VALUE #( %tky = <key>-%tky
                      %fail-cause = if_abap_behv=>cause-not_found )
        TO failed-entity.
      CONTINUE.
    ENDIF.

    " Check create buffer
    DATA(ls_data) = VALUE zentity( ).
    READ TABLE zbp_r_entity=>gt_create
      WITH KEY entity_id = <key>-EntityID INTO ls_data.
    IF sy-subrc <> 0.
      " Check update buffer
      READ TABLE zbp_r_entity=>gt_update
        WITH KEY entity_id = <key>-EntityID INTO ls_data.
    ENDIF.
    IF sy-subrc <> 0.
      " Fall back to DB
      SELECT SINGLE * FROM zentity
        WHERE entity_id = @<key>-EntityID INTO @ls_data.
    ENDIF.

    IF sy-subrc = 0.
      APPEND CORRESPONDING #( ls_data ) TO result.
    ELSE.
      APPEND VALUE #( %tky = <key>-%tky
                      %fail-cause = if_abap_behv=>cause-not_found )
        TO failed-entity.
    ENDIF.
  ENDLOOP.
ENDMETHOD.
```

### LOCK Handler

```abap
METHOD lock.
  " Implement pessimistic locking
  " On ABAP Cloud, use cl_abap_lock_object_factory or a custom lock table
  " For development, you can leave this empty initially
ENDMETHOD.
```

## Saver Class Methods

### Save Sequence Flow

```
COMMIT ENTITIES triggers:
  1. finalize()           — final calculations
  2. check_before_save()  — consistency check
  3. adjust_numbers()     — (late numbering only) assign final keys
  4. save()               — persist to DB / call BAPI
  5. cleanup()            — clear buffer

If finalize or check_before_save fails:
  → cleanup_finalize()    — clear buffer, no save
```

### finalize

```abap
METHOD finalize.
  " Run final calculations that involve multiple entities
  " Example: Calculate totals from child items
  " Access the buffer to perform cross-entity logic
ENDMETHOD.
```

### check_before_save

```abap
METHOD check_before_save.
  " Last consistency check — set raised_exception = abap_true to abort
  " Example: Verify all mandatory relationships exist
  " LOOP AT zbp_r_entity=>gt_create INTO DATA(ls_create).
  "   IF ls_create-field1 IS INITIAL.
  "     raised_exception = abap_true.
  "     EXIT.
  "   ENDIF.
  " ENDLOOP.
ENDMETHOD.
```

### save (Direct DB)

```abap
METHOD save.
  " Insert new records
  IF zbp_r_entity=>gt_create IS NOT INITIAL.
    INSERT zentity FROM TABLE @zbp_r_entity=>gt_create.
  ENDIF.

  " Update existing records
  LOOP AT zbp_r_entity=>gt_update INTO DATA(ls_update).
    UPDATE zentity FROM @ls_update.
  ENDLOOP.

  " Delete records
  LOOP AT zbp_r_entity=>gt_delete INTO DATA(ls_delete).
    DELETE FROM zentity WHERE entity_id = @ls_delete-entity_id.
  ENDLOOP.
ENDMETHOD.
```

### save (BAPI Wrapper)

```abap
METHOD save.
  " Process creates via BAPI
  LOOP AT zbp_r_entity=>gt_create INTO DATA(ls_create).
    DATA(lt_return) = VALUE bapiret2_t( ).
    " Call the released BAPI wrapper
    " Map buffer fields to BAPI import parameters
    " Check lt_return for errors
    " Map BAPI return messages to reported parameter
  ENDLOOP.

  " Process updates via BAPI
  LOOP AT zbp_r_entity=>gt_update INTO DATA(ls_update).
    " Call BAPI_xxx_CHANGE
  ENDLOOP.

  " Process deletes via BAPI
  LOOP AT zbp_r_entity=>gt_delete INTO DATA(ls_delete).
    " Call BAPI_xxx_DELETE
  ENDLOOP.
ENDMETHOD.
```

### cleanup and cleanup_finalize

```abap
METHOD cleanup.
  CLEAR: zbp_r_entity=>gt_create,
         zbp_r_entity=>gt_update,
         zbp_r_entity=>gt_delete.
ENDMETHOD.

METHOD cleanup_finalize.
  CLEAR: zbp_r_entity=>gt_create,
         zbp_r_entity=>gt_update,
         zbp_r_entity=>gt_delete.
ENDMETHOD.
```

## Late Numbering

Use when the final key is only available at save time (e.g., BAPI returns the key).

### BDEF

```
unmanaged implementation in class ZBP_R_ENTITY unique;
strict ( 2 );

define behavior for ZR_ENTITY alias Entity
persistent table zentity
late numbering
lock master
authorization master ( global )
{
  ...
}
```

### adjust_numbers Saver Method

```abap
CLASS lsc_Entity DEFINITION INHERITING FROM cl_abap_behavior_saver.
  PROTECTED SECTION.
    METHODS adjust_numbers REDEFINITION.
    METHODS save REDEFINITION.
    " ... other saver methods
ENDCLASS.

CLASS lsc_Entity IMPLEMENTATION.
  METHOD adjust_numbers.
    " Assign final keys here — called before save
    " mapped parameter is available to return the final keys
    LOOP AT mapped-entity ASSIGNING FIELD-SYMBOL(<map>).
      " Assign the final key (e.g., from number range or BAPI)
      <map>-EntityID = get_next_number( ).
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

With late numbering, consumers use `%pid` (preliminary ID) instead of the real key:
```abap
" Consumer creates with %pid
MODIFY ENTITIES OF ZR_Entity
  ENTITY Entity
  CREATE FROM VALUE #( (
    %cid = 'CID_1'
    Field1 = 'value' ) )
  MAPPED mapped.

" After COMMIT ENTITIES, convert preliminary to final key
CONVERT KEY OF ZR_Entity
  FROM mapped-entity[ 1 ]-%pid
  TO DATA(final_key).
```

## Adding Validations (Same as Managed)

Validations work the same way in unmanaged BOs:

**BDEF:**
```
validation validateStatus on save { create; field Status; }
```

**Implementation:**
```abap
METHOD validateStatus.
  READ ENTITIES OF ZR_Entity IN LOCAL MODE
    ENTITY Entity
    FIELDS ( Status )
    WITH CORRESPONDING #( keys )
    RESULT DATA(entities).

  LOOP AT entities INTO DATA(entity).
    IF entity-Status IS NOT INITIAL AND NOT entity-Status CA 'OAXR'.
      APPEND VALUE #( %tky = entity-%tky ) TO failed-entity.
      APPEND VALUE #( %tky = entity-%tky
        %msg = new_message_with_text(
          severity = if_abap_behv_message=>severity-error
          text = 'Invalid status' )
        %element-Status = if_abap_behv=>mk-on
      ) TO reported-entity.
    ENDIF.
  ENDLOOP.
ENDMETHOD.
```

**Note:** In unmanaged BOs, `READ ENTITIES ... IN LOCAL MODE` reads from YOUR transactional buffer via the `read` handler method. Make sure the `read` handler is properly implemented.

## Adding Determinations (Same as Managed)

```
determination setDefaultStatus on modify { create; }
```

```abap
METHOD setDefaultStatus.
  READ ENTITIES OF ZR_Entity IN LOCAL MODE
    ENTITY Entity
    FIELDS ( Status )
    WITH CORRESPONDING #( keys )
    RESULT DATA(entities).

  DELETE entities WHERE Status IS NOT INITIAL.
  CHECK entities IS NOT INITIAL.

  MODIFY ENTITIES OF ZR_Entity IN LOCAL MODE
    ENTITY Entity
    UPDATE FIELDS ( Status )
    WITH VALUE #( FOR entity IN entities
      ( %tky = entity-%tky Status = 'O' ) )
    REPORTED DATA(update_reported).

  reported = CORRESPONDING #( DEEP update_reported ).
ENDMETHOD.
```

**Note:** `MODIFY ENTITIES ... IN LOCAL MODE` in unmanaged BOs triggers YOUR `update` handler method. Ensure the update handler correctly merges changes.

## Adding Actions (Same as Managed)

Actions work identically:

**BDEF:**
```
action ( features : instance ) activate result [1] $self;
```

**Implementation:**
```abap
METHOD activate.
  MODIFY ENTITIES OF ZR_Entity IN LOCAL MODE
    ENTITY Entity
    UPDATE FIELDS ( Status )
    WITH VALUE #( FOR key IN keys
      ( %tky = key-%tky Status = 'A' ) )
    FAILED failed REPORTED reported.

  READ ENTITIES OF ZR_Entity IN LOCAL MODE
    ENTITY Entity
    ALL FIELDS WITH CORRESPONDING #( keys )
    RESULT DATA(entities).

  result = VALUE #( FOR entity IN entities
    ( %tky = entity-%tky %param = entity ) ).
ENDMETHOD.
```

## EML Quick Reference (Same as Managed)

EML syntax is identical — the difference is that it routes through YOUR handler methods:

```abap
" All EML operations go through the handler class
READ ENTITIES OF ZR_Entity IN LOCAL MODE ...    " → read handler
MODIFY ENTITIES OF ZR_Entity IN LOCAL MODE
  ENTITY Entity CREATE ...                       " → create handler
  ENTITY Entity UPDATE ...                       " → update handler
  ENTITY Entity DELETE ...                       " → delete handler
  ENTITY Entity EXECUTE action ...               " → action handler
```

## Workflow for Adding Behavior

1. **Read current BDEF**: `GetSource(name: "ZR_ENTITY", object_type: "BDEF")`
2. **Read current ABP class**: `GetSource(name: "ZBP_R_ENTITY", object_type: "CLAS", include: "implementations")`
3. **Edit BDEF** to add declaration: `EditSource` on the BDEF URL
4. **Edit ABP** to add handler method + optionally saver method updates
5. **Syntax check** both BDEF and class
6. **Activate** both (BDEF first, then class)
7. **Run unit tests** to verify
