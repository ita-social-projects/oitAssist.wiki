## Overview

To ensure consistency, readability, and maintainability, all unit tests should follow the naming convention:

`methodUnderTest_shouldExpectedBehavior_whenCondition`

This pattern clearly communicates:

- `methodUnderTest` - what is being tested
- `shouldExpectedBehavior` - what should happen
- `whenCondition` - under which condition

### Benefits

- Improves readability
- Simplifies debugging
- Makes test failures easier to understand
- Ensures consistency across the codebase

---

### Good examples

```java
upload_shouldReturnCreatedResponse_whenRequestIsValid
upload_shouldThrowValidationException_whenFileIsInvalid
upload_shouldSaveMultipleFiles_whenMultipleFilesProvided