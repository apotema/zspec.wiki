# Test Runner Features

ZSpec's test runner provides several advanced features to enhance your testing workflow.

## Environment Variables

ZSpec supports the following environment variables to control test execution:

| Variable | Default | Description |
|----------|---------|-------------|
| `TEST_VERBOSE` | `true` | Show each test result with timing |
| `TEST_FAIL_FIRST` | `false` | Stop on first failure |
| `TEST_FILTER` | none | Only run tests matching pattern |
| `TEST_JUNIT_PATH` | none | Write JUnit XML report to file |
| `TEST_DETECT_LEAKS` | `true` | Enable memory leak detection |
| `TEST_FAIL_ON_LEAK` | `true` | Fail tests that leak memory |
| `TEST_FAILED_ONLY` | `false` | Only show failed test output |
| `TEST_OUTPUT_FILE` | none | Write test output to file |

## Skip Test Prefix

Tests can be skipped by prefixing their name with `skip_`:

```zig
pub const MyTests = struct {
    test "skip_work in progress" {
        // This test will be skipped
        try expect.toBeTrue(false);
    }

    test "this runs normally" {
        try expect.toBeTrue(true);
    }
};
```

Skipped tests:
- Are counted separately in the summary
- Show as yellow/skipped in output
- Don't fail the test run

## Smart Stack Traces

When a test fails, ZSpec provides enhanced stack traces that:
- Filter out framework internals (runner.zig, zspec.zig, expect.zig)
- Filter out standard library frames
- Show source context around the failing line
- Highlight the exact line that failed

Example output:
```
Stack trace:
  [filtered framework frames]

Source context:
      10 |     const result = calculate(input);
   >  11 |     try expect.equal(result, 42);
      12 |     cleanup();
```

## Memory Leak Detection

ZSpec automatically detects memory leaks using `std.testing.allocator`:

```zig
pub const MEMORY_LEAK_DETECTION = struct {
    test "properly cleaned up allocation does not leak" {
        const data = try allocator.alloc(u8, 100);
        defer allocator.free(data);  // Properly freed
        @memset(data, 0);
        try expect.equal(data.len, 100);
    }
};
```

Control leak detection with environment variables:
```bash
# Disable leak detection
TEST_DETECT_LEAKS=false zig build example

# Detect but don't fail on leaks
TEST_FAIL_ON_LEAK=false zig build example
```

When a leak is detected:
- The test is marked with "Memory Leak Detected"
- By default, the test fails (`TEST_FAIL_ON_LEAK=true`)
- Leak count is shown in the summary

## Failed-Only Output Mode

For large test suites, you can hide passing tests:

```bash
TEST_FAILED_ONLY=true zig build example
```

This mode:
- Hides passing test output (green checkmarks)
- Shows only failed test details and stack traces
- Still shows the final summary (X of Y tests passed)
- Useful for CI/CD pipelines

## Output to File

Write test results to a file for logging or CI artifact collection:

```bash
TEST_OUTPUT_FILE=test-results.txt zig build example
```

This feature:
- Writes all test output to the specified file
- Strips ANSI escape codes for clean text output
- Still prints colorized output to terminal
- Useful for CI artifact collection and debugging

## JUnit XML Reports

Generate JUnit XML reports for CI integration:

```bash
TEST_JUNIT_PATH=results.xml zig build example
```

The XML report includes:
- Test names and classnames
- Pass/fail/skip status
- Execution time per test
- Failure messages

## Combining Features

Environment variables can be combined:

```bash
# CI-optimized configuration
TEST_FAILED_ONLY=true \
TEST_JUNIT_PATH=results.xml \
TEST_OUTPUT_FILE=test.log \
zig build example
```

## Slowest Tests Tracking

ZSpec automatically tracks and displays the 5 slowest tests at the end of each run:

```
Slowest 5 tests:
  0.15ms  complex calculation test
  0.09ms  database integration test
  0.05ms  file parsing test
  0.03ms  string manipulation test
  0.02ms  simple arithmetic test
```

This helps identify tests that may need optimization.
