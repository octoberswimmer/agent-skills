# Writing Apex Tests for aer

aer runs standard Apex `@IsTest` code — the same tests you'd run in a Salesforce org. This file
covers the conventions and the APIs aer supports.

## File and naming conventions

- **The file name must match the class name.** `AccountServiceTest.cls` must declare
  `class AccountServiceTest`. A mismatch fails to load.
- A `*-meta.xml` companion (`AccountServiceTest.cls-meta.xml`) is optional for aer but normal in
  SFDX projects:
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <ApexClass xmlns="http://soap.sforce.com/2006/04/metadata">
      <apiVersion>67.0</apiVersion>
      <status>Active</status>
  </ApexClass>
  ```
- **Test method names follow the existing codebase's convention** — aer imposes none. Read the
  surrounding test classes and match whatever they use (`testInsert`, `should_insert_account`,
  `insertAccount_setsDefaults`, …). When starting a new codebase or when existing names are
  inconsistent, use BDD-style `snake_case` describing the behavior
  (`creates_default_contact_for_new_account`).
- **`testMethod` is a reserved word** — never name a method `testMethod`.

## Test class skeleton

```apex
@IsTest
private class AccountServiceTest {

	@TestSetup
	static void setup() {
		// Runs once before each test method; data is rolled back and re-seeded per method.
		insert new Account(Name = 'Seed Co');
	}

	@IsTest
	static void ensure_default_contact_creates_one_contact() {
		Account a = [SELECT Id FROM Account LIMIT 1];

		Test.startTest();
		AccountService.ensureDefaultContact(a.Id);
		Test.stopTest();

		List<Contact> contacts = [SELECT Id FROM Contact WHERE AccountId = :a.Id];
		Assert.areEqual(1, contacts.size(), 'exactly one default contact expected');
	}
}
```

## Assertions

aer supports both assertion APIs. **Prefer the modern `Assert` class.**

| Modern `Assert` | Legacy `System` |
|------------------|------------------|
| `Assert.areEqual(expected, actual, msg)` | `System.assertEquals(expected, actual, msg)` |
| `Assert.areNotEqual(unexpected, actual, msg)` | `System.assertNotEquals(...)` |
| `Assert.isTrue(cond, msg)` | `System.assert(cond, msg)` |
| `Assert.isFalse(cond, msg)` | — |
| `Assert.isNull(value, msg)` / `Assert.isNotNull(...)` | — |
| `Assert.isInstanceOfType(instance, Type.class, msg)` | — |
| `Assert.fail(msg)` | — |

Always pass a message — it shows up on the FAIL line and saves a re-run to understand what broke.
Object equality follows Apex **reference semantics**, not Go value equality.

## `Test.startTest` / `Test.stopTest`

Wrap the code under test. `stopTest()` forces asynchronous work (queued `@future`, `Queueable`,
batch) to run synchronously and resets governor limits between setup and the assertion phase.
Assert **after** `stopTest()`.

## Mocking and stubbing

| API | Use |
|-----|-----|
| `Test.setMock(HttpCalloutMock.class, new MyMock())` | Stub HTTP callouts. Also `WebServiceMock` for SOAP. |
| `Test.createStub(MyClass.class, new MyStubProvider())` | Build a stub via the `StubProvider` interface for dependency injection. |
| `Test.getStandardPricebookId()` | Get the standard Pricebook2 Id in tests. |
| `Test.isRunningTest()` | True inside a test context. |
| `Test.loadData(SObjectType, 'resourceName')` | Load records from a static resource. |

## Permissions and running users

**The default test user has the System Administrator profile, which grants NO implicit access to
custom objects or custom fields** — exactly as in a real org. Custom metadata is loaded into the
schema, but field-level security still applies, so a SOQL/DML reference to a custom field the user
can't see fails with `No such column 'Foo__c' on entity 'Bar'` even though the field exists in your
source. This is FLS, not a missing field. (Standard objects/fields are visible by default.)

Grant the access the suite needs with `-p/--assign-perms` (repeatable), naming permission sets by
their developer name in your source tree:

```bash
aer test force-app --assign-perms My_Permission_Set --assign-perms Admin_Extras
```

For a permission set in a **managed package**, load the package and qualify the name with the
namespace prefix:

```bash
aer test force-app --package mypkg.pkg --assign-perms mypkg__Admin
```

Prefer `--assign-perms` over inserting `PermissionSetAssignment` rows by hand. Longer term,
consider writing tests that wrap the code under test in `System.runAs(user)` with a user explicitly
granted the needed permissions.

- `System.runAs(user) { ... }` switches the effective user for permission/sharing checks.
- A self-assigned permission set is honored under `runAs(self)` **only if** the assignment was
  inserted inside a `System.runAs` block; a top-level self-grant is not.

## Selecting tests by `@IsTest` annotation

These are standard `@IsTest` annotation parameters — not aer extensions. aer's contribution is the
CLI flags that let you select tests by them when organizing large suites:

| Annotation | Meaning | Select with |
|------------|---------|-------------|
| `@IsTest(testFor='ApexClass:AccountService')` | This test targets a specific class/trigger/etc. Can be class- or method-level. | `--for ApexClass:AccountService` |
| `@IsTest(critical=true)` | Marks a high-priority test. | `--critical` |

```apex
@IsTest(testFor='ApexClass:AccountService')
private class AccountServiceTest {
	@IsTest
	static void targets_account_service() {
		Assert.isTrue(true);
	}
}
```

## Loading dependencies

A test only sees what's loaded. Pass the **directory** that contains the test plus its
dependencies (not just the single test file) when classes reference each other, and load managed
packages and metadata the test relies on:

```bash
aer test force-app                                  # loads all classes + object metadata under force-app
aer test force-app --package-dir ./packages/        # plus managed packages
aer test force-app --feature PersonAccounts         # plus optional platform features
```

"Method not found" / unresolved-reference failures usually mean a dependency directory or package
wasn't loaded — not that the feature is missing from aer.

## Test-driven fixes

When fixing a discrepancy with real Salesforce behavior: **write a failing test that reproduces
the bug first**, then make the change, then re-run the exact command to confirm the test passes
and nothing else regressed. Ship the test in the same change as the fix.
