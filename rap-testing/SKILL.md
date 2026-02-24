---
name: rap-testing
description: "Create and run ABAP Unit tests for unmanaged RAP Business Objects on ABAP Cloud/BTP. Covers testing unmanaged RAP BOs where the developer manages the transactional buffer, testing handler methods (create/update/delete/read), testing the saver class, mocking BAPI calls, testing validations/determinations/actions via EML, and verifying buffer consistency. Use this skill whenever the user wants to write tests for unmanaged RAP BOs, test handler methods, test saver logic, mock persistence, or verify buffer management. Trigger on: 'unit test', 'test class', 'ABAP Unit', 'test double', 'test unmanaged', 'test handler', 'test saver', 'mock BAPI', 'test buffer'."
---

# RAP Unit Testing (Unmanaged)

This skill helps create ABAP Unit tests for **unmanaged** RAP Business Objects on ABAP Cloud/BTP.

## Key Difference from Managed Testing

Testing unmanaged BOs is more complex because:

1. **Buffer management is yours** — tests exercise YOUR create/update/delete/read handlers
2. **Saver class is yours** — you may need to test persistence logic separately
3. **BAPI mocking** — if wrapping BAPIs, you need to isolate BAPI calls in tests
4. **Buffer cleanup** — tests must ensure buffers are cleared between test methods
5. **No framework magic** — you can't rely on the managed framework to handle things automatically

The test doubles framework (`CL_BOTD_TXBUFDBL_BO_TEST_ENV`) still works, but with unmanaged BOs it doubles YOUR handler/saver implementations.

## Tools Used

- `GetSource` (object_type: "CLAS", include: "testclasses") — read existing test classes
- `WriteSource` (object_type: "CLAS", test_source: "...") — create/update test classes
- `EditSource` — modify test class source
- `RunUnitTests` — execute tests and see results
- `SyntaxCheck` — validate before running

## Testing Approaches

### 1. EML-Based Integration Tests (Recommended)
Test the full unmanaged stack end-to-end. EML calls go through your handler methods, validations trigger, and `COMMIT ENTITIES` triggers the saver class.

### 2. Direct Handler Method Testing
For complex buffer logic, you can test handler methods more directly by examining buffer state.

### 3. Saver Class Testing
Test the save method in isolation, particularly important for BAPI wrapper scenarios.

## EML-Based Integration Test Pattern

```abap
"! @testing ZR_CLASSIFICATION
CLASS ltcl_classification DEFINITION FINAL FOR TESTING
  DURATION SHORT
  RISK LEVEL HARMLESS.

  PRIVATE SECTION.
    CLASS-DATA: environment TYPE REF TO if_botd_txbufdbl_bo_test_env.

    CLASS-METHODS class_setup.
    CLASS-METHODS class_teardown.
    METHODS setup.
    METHODS teardown.

    " Test methods
    METHODS create_classification      FOR TESTING.
    METHODS update_classification      FOR TESTING.
    METHODS delete_classification      FOR TESTING.
    METHODS validate_status_success    FOR TESTING.
    METHODS validate_status_fail       FOR TESTING.
    METHODS action_activate            FOR TESTING.
    METHODS determine_default_status   FOR TESTING.
    METHODS read_after_create          FOR TESTING.
    METHODS buffer_consistency         FOR TESTING.
ENDCLASS.

CLASS ltcl_classification IMPLEMENTATION.

  METHOD class_setup.
    " Create test environment — doubles the transactional buffer
    environment = cl_botd_txbufdbl_bo_test_env=>create(
      VALUE #( ( name = 'ZR_CLASSIFICATION' ) ) ).
  ENDMETHOD.

  METHOD class_teardown.
    environment->destroy( ).
  ENDMETHOD.

  METHOD setup.
    environment->clear_doubles( ).
    " Also clear the handler's internal buffer
    CLEAR: zbp_r_classification=>gt_buffer_create,
           zbp_r_classification=>gt_buffer_update,
           zbp_r_classification=>gt_buffer_delete.
  ENDMETHOD.

  METHOD teardown.
    ROLLBACK ENTITIES.
    " Clear buffers again for safety
    CLEAR: zbp_r_classification=>gt_buffer_create,
           zbp_r_classification=>gt_buffer_update,
           zbp_r_classification=>gt_buffer_delete.
  ENDMETHOD.

  METHOD create_classification.
    " When: Create a new classification
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid       = 'CID_1'
        ClassType  = 'CT'
        Description = 'Test Classification'
        Status     = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " Then: Creation succeeds
    cl_abap_unit_assert=>assert_initial( failed ).
    cl_abap_unit_assert=>assert_not_initial( mapped-classification ).

    " Verify key was assigned (early numbering)
    cl_abap_unit_assert=>assert_not_initial(
      msg = 'Early numbering should assign a ClassID'
      act = mapped-classification[ 1 ]-ClassID ).

    " Commit to trigger saver
    COMMIT ENTITIES
      RESPONSE OF zr_classification
      FAILED DATA(commit_failed)
      REPORTED DATA(commit_reported).

    cl_abap_unit_assert=>assert_initial( commit_failed ).
  ENDMETHOD.

  METHOD update_classification.
    " Given: A classification exists
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Original'
        Status      = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " When: Update the description
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      UPDATE FIELDS ( Description )
      WITH VALUE #( (
        %tky        = mapped-classification[ 1 ]-%tky
        Description = 'Updated Description' ) )
      FAILED DATA(upd_failed)
      REPORTED DATA(upd_reported).

    " Then: Update succeeds
    cl_abap_unit_assert=>assert_initial( upd_failed ).

    " Verify via read (exercises YOUR read handler)
    READ ENTITIES OF zr_classification
      ENTITY Classification
      FIELDS ( Description )
      WITH VALUE #( ( %tky = mapped-classification[ 1 ]-%tky ) )
      RESULT DATA(result).

    cl_abap_unit_assert=>assert_equals(
      exp = 'Updated Description'
      act = result[ 1 ]-Description ).
  ENDMETHOD.

  METHOD delete_classification.
    " Given: A classification exists
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'To Delete'
        Status      = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " When: Delete the classification
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      DELETE FROM VALUE #( ( %tky = mapped-classification[ 1 ]-%tky ) )
      FAILED DATA(del_failed)
      REPORTED DATA(del_reported).

    " Then: Deletion succeeds
    cl_abap_unit_assert=>assert_initial( del_failed ).
  ENDMETHOD.

  METHOD validate_status_fail.
    " Given/When: Create with invalid status
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Bad Status'
        Status      = 'Z' ) )    " Invalid status
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " Commit to trigger on-save validations
    COMMIT ENTITIES
      RESPONSE OF zr_classification
      FAILED DATA(commit_failed)
      REPORTED DATA(commit_reported).

    " Then: Validation should fail
    cl_abap_unit_assert=>assert_not_initial(
      msg = 'Validation should reject invalid status'
      act = commit_failed ).
  ENDMETHOD.

  METHOD validate_status_success.
    " Given/When: Create with valid status
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Good Status'
        Status      = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    COMMIT ENTITIES
      RESPONSE OF zr_classification
      FAILED DATA(commit_failed)
      REPORTED DATA(commit_reported).

    cl_abap_unit_assert=>assert_initial(
      msg = 'Valid status should pass validation'
      act = commit_failed ).
  ENDMETHOD.

  METHOD action_activate.
    " Given: A classification with open status
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Action Test'
        Status      = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " When: Execute activate action
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      EXECUTE activate FROM VALUE #( (
        %tky = mapped-classification[ 1 ]-%tky ) )
      RESULT DATA(action_result)
      FAILED DATA(act_failed)
      REPORTED DATA(act_reported).

    " Then: Status should be 'A' (Active)
    cl_abap_unit_assert=>assert_initial( act_failed ).
    cl_abap_unit_assert=>assert_equals(
      exp = 'A'
      act = action_result[ 1 ]-%param-Status ).
  ENDMETHOD.

  METHOD determine_default_status.
    " Given/When: Create without specifying status
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Default Status Test' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " Then: Determination should set default status
    READ ENTITIES OF zr_classification
      ENTITY Classification
      FIELDS ( Status )
      WITH VALUE #( ( %tky = mapped-classification[ 1 ]-%tky ) )
      RESULT DATA(result).

    cl_abap_unit_assert=>assert_equals(
      msg = 'Determination should set default status'
      exp = 'O'
      act = result[ 1 ]-Status ).
  ENDMETHOD.

  METHOD read_after_create.
    " This test is specific to unmanaged — verifies the read handler
    " correctly reads from the transactional buffer after create

    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Read Test'
        Status      = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " Read immediately (before commit) — must come from buffer
    READ ENTITIES OF zr_classification
      ENTITY Classification
      ALL FIELDS
      WITH VALUE #( ( %tky = mapped-classification[ 1 ]-%tky ) )
      RESULT DATA(result)
      FAILED DATA(read_failed).

    cl_abap_unit_assert=>assert_initial( read_failed ).
    cl_abap_unit_assert=>assert_equals(
      exp = 'Read Test'
      act = result[ 1 ]-Description ).
  ENDMETHOD.

  METHOD buffer_consistency.
    " Unmanaged-specific: verify create then update works in buffer

    " Create
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      CREATE FIELDS ( ClassType Description Status )
      WITH VALUE #( (
        %cid        = 'CID_1'
        ClassType   = 'CT'
        Description = 'Original'
        Status      = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    " Update the just-created instance (still in buffer)
    MODIFY ENTITIES OF zr_classification
      ENTITY Classification
      UPDATE FIELDS ( Description )
      WITH VALUE #( (
        %tky        = mapped-classification[ 1 ]-%tky
        Description = 'Modified in Buffer' ) )
      FAILED DATA(upd_failed)
      REPORTED DATA(upd_reported).

    cl_abap_unit_assert=>assert_initial( upd_failed ).

    " Read should return the updated value
    READ ENTITIES OF zr_classification
      ENTITY Classification
      FIELDS ( Description )
      WITH VALUE #( ( %tky = mapped-classification[ 1 ]-%tky ) )
      RESULT DATA(result).

    cl_abap_unit_assert=>assert_equals(
      msg = 'Buffer should reflect the update on a newly created instance'
      exp = 'Modified in Buffer'
      act = result[ 1 ]-Description ).
  ENDMETHOD.

ENDCLASS.
```

## Running Tests with MCP Tools

```
RunUnitTests(object_url: "/sap/bc/adt/oo/classes/ZBP_R_CLASSIFICATION")
```

## Unmanaged-Specific Test Considerations

### 1. Buffer Cleanup Between Tests
Always clear the handler's transactional buffer in `setup` and `teardown`:
```abap
METHOD setup.
  environment->clear_doubles( ).
  CLEAR: zbp_r_entity=>gt_buffer_create,
         zbp_r_entity=>gt_buffer_update,
         zbp_r_entity=>gt_buffer_delete.
ENDMETHOD.
```

### 2. Testing the Read Handler
In managed BOs, `READ ENTITIES` goes through the framework. In unmanaged, it goes through YOUR `read` method. Test that:
- Read returns data from create buffer (before commit)
- Read returns data from update buffer
- Read does NOT return deleted instances
- Read falls back to DB for unchanged instances

### 3. Testing Early Numbering
Verify the create handler assigns keys:
```abap
cl_abap_unit_assert=>assert_not_initial(
  msg = 'Create handler should assign key'
  act = mapped-entity[ 1 ]-EntityID ).
```

### 4. Testing %control Flag Handling
Verify the update handler only modifies specified fields:
```abap
" Create with Field1='A', Field2='B'
" Update only Field1='C' (Field2 not in FIELDS list)
" Read back — Field2 should still be 'B'
```

### 5. Testing BAPI Wrappers
If the saver calls BAPIs, you may want to test the saver in isolation:
- Create test data in the buffer
- Call `COMMIT ENTITIES`
- Verify the BAPI was called (or verify DB state)
- For true isolation, consider wrapping BAPI calls behind an interface and using test doubles

## Test Naming Conventions

Follow a clear pattern:
- `create_[entity]` — test basic creation + key assignment
- `update_[entity]` — test update with %control handling
- `delete_[entity]` — test deletion
- `validate_[name]_success` — test validation with valid data
- `validate_[name]_fail` — test validation with invalid data
- `action_[name]` — test action execution
- `determine_[name]` — test determination runs
- `read_after_create` — test buffer read consistency
- `buffer_consistency` — test create+update in buffer
- `create_[child]_by_assoc` — test create-by-association

## Test Best Practices

1. **Always clear buffers in setup/teardown** — unmanaged buffers are class-data; they persist across test methods
2. **Use `ROLLBACK ENTITIES` in teardown** — rollback the transactional context
3. **Test read handler explicitly** — unique to unmanaged; verify buffer + DB fallback
4. **Test %control handling** — verify partial updates work correctly
5. **Test early numbering** — verify keys are assigned in create handler
6. **For `on save` validations, use `COMMIT ENTITIES`** — triggers the full save sequence
7. **Keep tests independent** — each test creates its own data
8. **Test buffer edge cases** — create then update, create then delete, update non-existent
