# fwktest_bash

A lightweight, zero-dependency unit testing framework written in pure Bash 5+.

## Features

- **Zero External Dependencies:** Pure Bash 5+ implementation—no `bats`, Python, or external test runners required.
- **Automatic Test Discovery:** Automatically discovers and executes all `test_*` functions inside your test files.
- **Microsecond Execution Timing:** Uses Bash 5's `${EPOCHREALTIME}` for zero-fork, microsecond-precision benchmarks per test function, per file, and across the entire suite.
- **Rich Built-in Assertions:** Ready-to-use assertions for strings, integers, exit codes, files, directories, file contents, arrays, and custom `--eval` expressions.
- **Clear Colored Output:** Tracks passed/failed assertion counts per test and prints concise summaries.

## Requirements

- **Bash 5.0+**

## Installation

Clone directly or add `fwktest_bash` as a git submodule in your project:

```bash
git submodule add https://github.com/Madophs/fwktest_bash tests/fwktest_bash
```

## Quickstart

1. Create a test file (e.g., `tests/test_example.sh`) defining functions prefixed with `test_`:

   ```bash
   #!/usr/bin/env bash

   function test_math_and_strings() {
       local result=$(( 2 + 2 ))
       fwktest_assert_digit_equals "${result}" 4
       fwktest_assert_string_equals "hello" "hello"
   }

   function test_exit_codes() {
       (exit 1)
       fwktest_assert_exit_code_equals $? 1
   }
   ```

2. Create a runner script (`tests/run_tests.sh`):

   ```bash
   #!/usr/bin/env bash

   source ./fwktest_bash/fwktest_incl.sh

   fwktest_add_test_dir "."
   fwktest_evaluate "${1}"
   ```

3. Run your tests:

   ```bash
   bash ./run_tests.sh
   ```

   *(Optionally pass a filename filter as an argument, e.g., `bash ./run_tests.sh example`, to run matching test files only.)*

## Built-in Assertions

### Strings & Integers
- `fwktest_assert_string_equals <str1> <str2>`
- `fwktest_assert_not_string_equals <str1> <str2>`
- `fwktest_assert_digit_equals <int1> <int2>`
- `fwktest_assert_not_digit_equals <int1> <int2>`
- `fwktest_assert_digit_less_than <int1> <int2>`
- `fwktest_assert_digit_greater_than <int1> <int2>`

### Exit Codes & Custom Expressions
- `fwktest_assert_exit_code_equals <actual> <expected>`
- `fwktest_assert_not_exit_code_equals <actual> <expected>`
- `fwktest_eval [--eval] <expression>`

### Files & Directories
- `fwktest_assert_file <path>` / `fwktest_assert_not_file <path>`
- `fwktest_assert_dir <path>` / `fwktest_assert_not_dir <path>`
- `fwktest_assert_executable <path>` / `fwktest_assert_not_executable <path>`
- `fwktest_assert_file_content_same_as <file1> <file2>`
- `fwktest_assert_not_file_content_same_as <file1> <file2>`

### Arrays
- `fwktest_assert_array_contains <array_name> <value>`
- `fwktest_assert_not_array_contains <array_name> <value>`

## Running the Included Examples

```bash
bash ./fwktest_example.sh
```

## License

This project is licensed under the [GPL-3.0 License](LICENSE).
