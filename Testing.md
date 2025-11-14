# Testing

## Overview

The STM32 Platform provides two testing approaches:

1. **Platform Tests** - Unit tests for the platform itself (in `tests/` directory)
2. **Application Testing Starter Kit** - For testing YOUR application logic (optional, added via VS Code extension)

---

## Platform Tests

The platform repository includes comprehensive unit tests using the Unity framework.

### What's Tested

- ✅ Queue implementation (`test_utils.c`)
- ✅ CAN message handling (`test_can.c`)
- ✅ UART communication (`test_uart.c`)
- ✅ Database operations (`test_database.c`)
- ✅ Hash table routing (`test_hashtable.c`)

### Running Platform Tests

```bash
cd tests
cmake -S . -B build -G Ninja
cmake --build build
ctest --output-on-failure
```

### Test Results

- **49 unit tests** passing
- **40%+ code coverage**
- **CI/CD** runs on every push via GitHub Actions

**Note:** You don't need to run these tests as a platform user - they validate the platform itself.

---

## Application Testing Starter Kit

Test YOUR application logic (business logic, algorithms, state machines) without hardware.

### What to Test

#### ✅ DO Test:
- Business logic and algorithms
- State machines and transitions  
- Data processing and parsing
- Calculations (PID, filters, etc.)
- Decision logic
- Error handling paths
- Boundary conditions

#### ❌ DON'T Test:
- HAL functions (tested by ST)
- Platform functions (tested in platform repo)
- Hardware behavior
- DMA transfers
- Interrupt timing

### Getting the Test Kit

When integrating the platform via VS Code extension, select **"Yes"** when prompted:

```
Include unit testing starter kit?
(Unity framework + GitHub Actions)
```

This creates a `tests/` directory in your project with:

- **CMakeLists.txt** - Build configuration
- **test_example.c** - Template showing test structure
- **tests.yml** - GitHub Actions workflow
- **README.md** - Comprehensive guide

### Example Test

```c
#include "unity.h"
#include "vehicle_control.h"  // Your module

void setUp(void) {
    // Setup before each test
}

void tearDown(void) {
    // Cleanup after each test
}

void test_CalculateThrottle_WithValidInput_ReturnsCorrectValue(void) {
    // Arrange
    float pedal_position = 0.5f;
    float max_throttle = 100.0f;
    
    // Act
    float throttle = CalculateThrottle(pedal_position, max_throttle);
    
    // Assert
    TEST_ASSERT_FLOAT_WITHIN(0.01f, 50.0f, throttle);
}

void test_StateMachine_OnStartEvent_TransitionsToRunning(void) {
    // Arrange
    InitStateMachine();
    TEST_ASSERT_EQUAL(STATE_IDLE, GetCurrentState());
    
    // Act
    ProcessEvent(EVENT_START);
    
    // Assert
    TEST_ASSERT_EQUAL(STATE_RUNNING, GetCurrentState());
}

int main(void) {
    UNITY_BEGIN();
    RUN_TEST(test_CalculateThrottle_WithValidInput_ReturnsCorrectValue);
    RUN_TEST(test_StateMachine_OnStartEvent_TransitionsToRunning);
    return UNITY_END();
}
```

### Building Your Tests

```bash
cd tests
cmake -S . -B build -G Ninja
cmake --build build
ctest --output-on-failure
```

### Continuous Integration

The test kit includes a GitHub Actions workflow (`tests.yml`). Copy it to `.github/workflows/`:

```bash
mkdir -p .github/workflows
cp tests/tests.yml .github/workflows/
```

Tests will run automatically on:
- Every push to main/develop
- Every pull request
- Manual workflow dispatch

---

## Unity Test Framework

The application test kit uses Unity - a lightweight unit testing framework for C.

### Common Assertions

```c
// Boolean
TEST_ASSERT_TRUE(condition);
TEST_ASSERT_FALSE(condition);

// Equality
TEST_ASSERT_EQUAL(expected, actual);
TEST_ASSERT_EQUAL_INT(expected, actual);
TEST_ASSERT_EQUAL_UINT16(expected, actual);

// Floating point
TEST_ASSERT_FLOAT_WITHIN(delta, expected, actual);

// Pointers
TEST_ASSERT_NULL(pointer);
TEST_ASSERT_NOT_NULL(pointer);

// Arrays
TEST_ASSERT_EQUAL_UINT8_ARRAY(expected, actual, length);

// Strings
TEST_ASSERT_EQUAL_STRING(expected, actual);
```

### Test Organization

Structure your tests with:

```c
void setUp(void) {
    // Called before EACH test
    // Initialize variables, reset state
}

void tearDown(void) {
    // Called after EACH test  
    // Free memory, cleanup
}

void test_Feature_Scenario_ExpectedBehavior(void) {
    // Arrange - Set up test data
    // Act - Execute the code under test
    // Assert - Verify expected results
}
```

---

## Best Practices

### Test Naming Convention

Use descriptive names:
- `test_ModuleName_InputCondition_ExpectedResult`
- Example: `test_PIDController_ZeroError_ReturnsZeroOutput`

### Test Independence

Each test should:
- ✅ Run independently (no dependencies on other tests)
- ✅ Clean up after itself (use `tearDown()`)
- ✅ Test one specific behavior

### Coverage Goals

Aim to test:
- ✅ Happy path (normal operation)
- ✅ Error conditions (invalid inputs)
- ✅ Boundary conditions (min/max values)
- ✅ Edge cases (zero, null, empty)

### Example: Comprehensive Testing

```c
// Test normal operation
void test_SensorFilter_NormalReadings_ReturnsAverage(void) {
    float readings[] = {10.0f, 10.1f, 9.9f, 10.2f};
    float result = ApplySensorFilter(readings, 4);
    TEST_ASSERT_FLOAT_WITHIN(0.1f, 10.05f, result);
}

// Test error handling
void test_SensorFilter_NullPointer_ReturnsError(void) {
    float result = ApplySensorFilter(NULL, 4);
    TEST_ASSERT_EQUAL_FLOAT(-1.0f, result);
}

// Test boundary condition
void test_SensorFilter_SingleReading_ReturnsSameValue(void) {
    float readings[] = {42.0f};
    float result = ApplySensorFilter(readings, 1);
    TEST_ASSERT_EQUAL_FLOAT(42.0f, result);
}

// Test outlier rejection
void test_SensorFilter_WithOutlier_FiltersCorrectly(void) {
    float readings[] = {10.0f, 10.1f, 100.0f, 10.2f};
    float result = ApplySensorFilter(readings, 4);
    TEST_ASSERT_FLOAT_WITHIN(0.2f, 10.1f, result);
}
```

---

## Resources

- [Unity Test Framework Documentation](https://github.com/ThrowTheSwitch/Unity)
- [Test-Driven Development in Embedded C](http://www.throwtheswitch.org/build/example)
- [Application Test Kit README](../test-kit/README.md)
- [Platform Test Suite](../tests/)

---

## FAQ

**Q: Do I need to test the platform functions?**  
A: No, the platform is already tested. Focus on testing YOUR application logic.

**Q: Can I test code that uses P_CAN, P_UART, etc.?**  
A: Yes! Test the logic that processes the data, not the platform API calls themselves.

**Q: How do I test without actual hardware?**  
A: Test your algorithms and logic in isolation. Mock any hardware-specific data.

**Q: What test coverage should I aim for?**  
A: Start with critical paths and error handling. 70%+ coverage is a good goal.

**Q: Can I use a different test framework?**  
A: Yes, but Unity is lightweight and well-suited for embedded C.
