## Overview

To ensure consistency, readability, and maintainability, all unit tests should follow the naming convention:

`methodUnderTest_ShouldExpectedBehavior_WhenCondition`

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
upload_ShouldReturnCreatedResponse_WhenRequestIsValid
upload_ShouldThrowValidationException_WhenFileIsInvalid
upload_ShouldSaveMultipleFiles_WhenMultipleFilesProvided