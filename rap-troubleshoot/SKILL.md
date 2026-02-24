---
name: rap-troubleshoot
description: "Diagnose and fix common unmanaged RAP development issues on ABAP Cloud/BTP. Covers transactional buffer errors, saver class failures, handler method issues, lock handling problems, numbering issues (early/late), BAPI wrapper errors, activation errors, runtime dumps, CDS view problems, EML routing through handlers, authorization issues, and performance debugging. Use this skill whenever the user encounters unmanaged RAP errors, buffer inconsistency, saver failures, lock errors, BAPI return mapping issues, or says things like 'my unmanaged BO is broken', 'save method fails', 'buffer data lost', 'lock error', 'handler not called', 'BAPI returns error'. Also use for general unmanaged RAP troubleshooting and debugging."
---

# RAP Unmanaged Troubleshooting & Debugging

This skill helps diagnose and fix common issues specific to **unmanaged** RAP Business Objects on ABAP Cloud/BTP.

## Diagnostic Tools

| Tool | Purpose |
|------|---------|
| `SyntaxCheck` | Validate BDEF, CDS, or ABAP source before activation |
| `GetInactiveObjects` | See what needs activation |
| `RunATCCheck` | Code quality and best practice checks |
| `RunUnitTests` | Run tests to reproduce issues |
| `ListDumps` | Find runtime errors (short dumps) |
| `GetDump` | Get dump details including stack trace |
| `GetSource` | Read current source code |
| `GetClassInfo` | Check class metadata and methods |
| `FindReferences` | Find where an object is used |
| `GetCallersOf` / `GetCalleesOf` | Trace call hierarchy |
| `SetBreakpoint` / `DebuggerListen` | Interactive debugging |
| `ListTraces` / `GetTrace` | Performance analysis |

## Diagnostic Workflow

### Step 1: Identify the Problem Category

Unmanaged BOs have unique failure modes. Ask or infer:
- **Buffer inconsistency** → handler method logic error
- **Saver failure** → save sequence issue (finalize/check_before_save/save)
- **Data not persisting** → saver `save` method not writing to DB
- **Lock errors** → lock handler not implemented or wrong lock object
- **Key assignment failure** → early/late numbering logic error
- **BAPI errors** → BAPI return messages not mapped
- **EML operations failing** → handler method not implemented or has error
- **Activation error** → BDEF syntax or dependency issue
- **Runtime dump** → logic error in handler/saver

### Step 2: Gather Information

```
GetInactiveObjects()
GetSource(name: "ZR_ENTITY", object_type: "BDEF")
GetSource(name: "ZBP_R_ENTITY", object_type: "CLAS", include: "implementations")
SyntaxCheck(content, url)
ListDumps(user: "current")
```

## Common Issues & Solutions

### 1. Transactional Buffer Inconsistency

**Symptom:** Data appears lost between create and read, or updates overwrite wrong data.

**Common causes:**

**Create buffer not checked during update/read:**
```abap
" WRONG: Only reads from DB, misses buffered creates
METHOD read.
  SELECT SINGLE * FROM zentity WHERE entity_id = @key-EntityID INTO @ls_data.
ENDMETHOD.

" CORRECT: Check buffer first, then DB
METHOD read.
  READ TABLE zbp_r_entity=>gt_buffer_create
    WITH KEY entity_id = key-EntityID INTO ls_data.
  IF sy-subrc <> 0.
    SELECT SINGLE * FROM zentity WHERE entity_id = @key-EntityID INTO @ls_data.
  ENDIF.
ENDMETHOD.
```

**Buffer not cleared after save:**
```abap
" WRONG: Cleanup doesn't clear all buffers
METHOD cleanup.
  CLEAR zbp_r_entity=>gt_buffer_create.
  " Forgot gt_buffer_update and gt_buffer_delete!
ENDMETHOD.

" CORRECT: Clear everything
METHOD cleanup.
  CLEAR: zbp_r_entity=>gt_buffer_create,
         zbp_r_entity=>gt_buffer_update,
         zbp_r_entity=>gt_buffer_delete.
ENDMETHOD.
```

**Delete buffer not checked during read:**
```abap
" A deleted instance should not be readable
METHOD read.
  " First check if it's in the delete buffer
  READ TABLE zbp_r_entity=>gt_buffer_delete
    WITH KEY entity_id = key-EntityID TRANSPORTING NO FIELDS.
  IF sy-subrc = 0.
    " Instance is marked for deletion — return not found
    APPEND VALUE #( %tky = key-%tky
                    %fail-cause = if_abap_behv=>cause-not_found )
      TO failed-entity.
    CONTINUE.
  ENDIF.
  " ... then check create buffer, then DB
ENDMETHOD.
```

### 2. Saver Class Failures

**Symptom:** `COMMIT ENTITIES` returns `sy-subrc <> 0`, data not saved.

**Diagnosis:**
```
SetBreakpoint(program: "ZBP_R_ENTITY", method: "finalize", line: 1, kind: "line")
SetBreakpoint(program: "ZBP_R_ENTITY", method: "check_before_save", line: 1, kind: "line")
SetBreakpoint(program: "ZBP_R_ENTITY", method: "save", line: 1, kind: "line")
```

**Save sequence flow:**
```
finalize() → check_before_save() → adjust_numbers() → save() → cleanup()
     ↓ fail            ↓ fail
  cleanup_finalize()  cleanup_finalize()
```

**Common causes:**

**finalize raises exception:**
```abap
" Check if finalize is setting raised_exception = abap_true
" or raising an exception. This prevents save from being called.
```

**check_before_save sets raised_exception:**
```abap
METHOD check_before_save.
  " If this flag is set, save is NOT called
  " raised_exception = abap_true.  " ← Check if this is being set incorrectly
ENDMETHOD.
```

**save method SQL error:**
```abap
" Check for duplicate key inserts
IF zbp_r_entity=>gt_buffer_create IS NOT INITIAL.
  INSERT zentity FROM TABLE @zbp_r_entity=>gt_buffer_create.
  " If duplicate key exists, this raises an exception
  " Fix: Check for existing record before insert, or use MODIFY
ENDIF.
```

### 3. Handler Method Not Called

**Symptom:** EML operation succeeds but nothing happens (no buffer changes, no validation).

**Common causes:**

**Handler method signature mismatch:**
```abap
" WRONG: Method signature doesn't match BDEF
METHODS create FOR MODIFY
  IMPORTING entities FOR CREATE Entity.  " 'Entity' must match BDEF alias

" Check BDEF alias:
" define behavior for ZR_ENTITY alias Entity    ← this alias
```

**Missing handler method for operation:**
```abap
" If BDEF declares 'create;' but there's no create handler method,
" the operation silently does nothing in unmanaged BOs.
" In managed BOs, the framework handles it. In unmanaged, YOU must.
```

**Missing `IN LOCAL MODE` in EML within handler:**
```abap
" When calling EML inside a handler method (e.g., in a validation),
" use IN LOCAL MODE to bypass authorization and route to your handlers
READ ENTITIES OF ZR_Entity IN LOCAL MODE ...
```

### 4. Lock Handling Issues

**Symptom:** "Object is locked by another user" or concurrent edits overwrite each other.

**Missing lock implementation:**
```abap
" If the lock method is empty, no locking happens.
" This means multiple users can edit the same record simultaneously.
METHOD lock.
  " This is empty — no protection!
ENDMETHOD.
```

**Lock not released on error:**
```abap
" Locks should be released by the framework after COMMIT/ROLLBACK ENTITIES
" But if you're using custom lock logic, ensure cleanup releases locks
```

**Fix — implement basic locking:**
```abap
METHOD lock.
  LOOP AT keys ASSIGNING FIELD-SYMBOL(<key>).
    TRY.
        " Use a lock object (must be created in ABAP Dictionary)
        " Or use a custom lock table approach
        " On BTP, cl_abap_lock_object_factory may be available
    CATCH cx_abap_foreign_lock INTO DATA(lx_lock).
        APPEND VALUE #( %tky = <key>-%tky ) TO failed-entity.
        APPEND VALUE #( %tky = <key>-%tky
          %msg = new_message_with_text(
            severity = if_abap_behv_message=>severity-error
            text = |Locked by { lx_lock->user }| )
        ) TO reported-entity.
    ENDTRY.
  ENDLOOP.
ENDMETHOD.
```

### 5. Key Assignment / Numbering Issues

**Symptom:** Keys are not assigned, duplicate keys, or `%pid` not converted.

**Early numbering — key not returned in mapped:**
```abap
" WRONG: Forgot to return the assigned key
METHOD create.
  ...
  " Missing: APPEND to mapped-entity
ENDMETHOD.

" CORRECT:
APPEND VALUE #(
  %cid     = <entity>-%cid
  EntityID = lv_new_id
) TO mapped-entity.
```

**Late numbering — adjust_numbers not filling mapped:**
```abap
METHOD adjust_numbers.
  " mapped parameter contains entries with %pid (preliminary ID)
  " You must fill the final key values
  LOOP AT mapped-entity ASSIGNING FIELD-SYMBOL(<map>).
    <map>-EntityID = get_next_number( ).  " Assign final key
  ENDLOOP.
ENDMETHOD.
```

**Late numbering — consumer not using CONVERT KEY:**
```abap
" After COMMIT ENTITIES with late numbering, the consumer must:
CONVERT KEY OF ZR_Entity
  FROM mapped-entity[ 1 ]-%pid
  TO DATA(final_key).
" Without this, the consumer only has the preliminary ID
```

### 6. BAPI Wrapper Issues

**Symptom:** BAPI returns errors, data not saved, return messages lost.

**BAPI return messages not mapped to RAP reported:**
```abap
" WRONG: Ignoring BAPI return
CALL FUNCTION 'BAPI_XXX_CREATE'
  IMPORTING return = lt_return.
" lt_return is never checked!

" CORRECT: Map to RAP reported
LOOP AT lt_return INTO DATA(ls_return) WHERE type CA 'EAX'.
  APPEND VALUE #(
    %tky = ls_current_key
    %msg = new_message_with_text(
      severity = COND #(
        WHEN ls_return-type = 'E' THEN if_abap_behv_message=>severity-error
        WHEN ls_return-type = 'A' THEN if_abap_behv_message=>severity-error
        WHEN ls_return-type = 'W' THEN if_abap_behv_message=>severity-warning )
      text = ls_return-message )
  ) TO reported-entity.
ENDLOOP.
```

**BAPI not released for ABAP Cloud:**
```abap
" Error: Function module 'BAPI_XXX' is not released
" Fix: Search for a released wrapper or API class
SearchObject(query: "BAPI_XXX*")
" Look for objects with C1 release contract
```

### 7. %control Flag Not Respected in Update

**Symptom:** Updating one field overwrites other fields with initial values.

```abap
" WRONG: Overwrites all fields regardless of %control
METHOD update.
  DATA(ls_new) = CORRESPONDING zentity( <entity> ).
  APPEND ls_new TO gt_buffer_update.  " All fields overwritten!
ENDMETHOD.

" CORRECT: Only update fields where %control is set
METHOD update.
  " Read current state first
  ...
  " Then apply only changed fields
  IF <entity>-%control-Field1 = if_abap_behv=>mk-on.
    ls_current-field1 = <entity>-Field1.
  ENDIF.
  IF <entity>-%control-Field2 = if_abap_behv=>mk-on.
    ls_current-field2 = <entity>-Field2.
  ENDIF.
  APPEND ls_current TO gt_buffer_update.
ENDMETHOD.
```

### 8. BDEF Activation Errors (Same as Managed)

**Strict mode violations:**
```
" Error: strict(2) requires authorization master
authorization master ( global )  " Must specify this
```

**Missing handler method declaration:**
```
" Error: Handler method for operation 'create' not found
" Fix: Ensure the handler class declares all CRUD methods
```

### 9. Authorization Issues

Same as managed — quick development fix:
```abap
METHOD get_global_authorizations.
  result = VALUE #( %create = if_abap_behv=>auth-allowed
                    %update = if_abap_behv=>auth-allowed
                    %delete = if_abap_behv=>auth-allowed ).
ENDMETHOD.
```

### 10. Performance Issues (Unmanaged-Specific)

**N+1 reads in handler:**
```abap
" WRONG: Reading DB for each entity in loop
LOOP AT entities ASSIGNING FIELD-SYMBOL(<entity>).
  SELECT SINGLE * FROM zentity WHERE entity_id = @<entity>-EntityID INTO @ls_data.
ENDLOOP.

" CORRECT: Batch read
SELECT * FROM zentity
  FOR ALL ENTRIES IN @entities
  WHERE entity_id = @entities-EntityID
  INTO TABLE @DATA(lt_existing).
```

**Buffer search performance:**
```abap
" For large buffers, use sorted/hashed tables instead of standard
CLASS-DATA: gt_buffer_create TYPE SORTED TABLE OF zentity
              WITH UNIQUE KEY entity_id.
```

## Interactive Debugging

For complex handler/saver issues, set breakpoints in the specific methods:

```
" Debug handler method
SetBreakpoint(
  program: "ZBP_R_CLASSIFICATION",
  method: "create",
  line: 1,
  kind: "line"
)

" Debug saver method
SetBreakpoint(
  program: "ZBP_R_CLASSIFICATION",
  method: "save",
  line: 1,
  kind: "line"
)

" Trigger operation, then listen
DebuggerListen(timeout: 120)
DebuggerAttach(debuggee_id: "<from listen>")
DebuggerGetVariables(variable_ids: ["@ROOT"])
DebuggerStep(step_type: "stepOver")
DebuggerDetach()
```

## ATC Quality Checks

```
RunATCCheck(object_url: "/sap/bc/adt/oo/classes/ZBP_R_CLASSIFICATION")
RunATCCheck(object_url: "/sap/bc/adt/bdef/zr_classification")
```

Common ATC findings for unmanaged RAP:
- Missing error handling in handler methods
- Buffer not cleared in cleanup methods
- Hard-coded values instead of message classes
- Missing lock implementation
- Unreleased API usage (ABAP Cloud restriction)
