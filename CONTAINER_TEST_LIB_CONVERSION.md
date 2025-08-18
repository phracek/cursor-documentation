# Container Test Library - Shell to Python Conversion

This document describes the conversion of `container-test-lib.sh` to Python (`container_test_lib.py`).

## Overview

The original `container-test-lib.sh` was a comprehensive shell script providing container testing functionality with 100+ functions. It has been converted to a Python class `ContainerTestLib` that provides equivalent functionality with improved maintainability and integration with the existing Python codebase.

## Key Features

### Core Functionality
- **Container Management**: Create, start, stop, and clean up containers
- **Image Management**: Build, pull, and clean up container images  
- **S2I Support**: Source-to-Image build functionality
- **Environment Testing**: Check environment variables and SCL configurations
- **HTTP Testing**: Test web application responses
- **Documentation Testing**: Validate container documentation

### Improvements Over Shell Version
- **Type Safety**: Full type hints for better IDE support and error catching
- **Error Handling**: Proper exception handling with detailed error messages
- **Logging**: Structured logging instead of echo statements
- **Modularity**: Object-oriented design for better code organization
- **Fallback Support**: Standalone operation when container_ci_suite modules unavailable
- **Consistent Command Execution**: Uses `utils.run_command` throughout for consistent behavior

## Function Mapping

| Shell Function | Python Method | Description |
|----------------|---------------|-------------|
| `ct_init` | `ct_init()` | Initialize testing environment |
| `ct_cleanup` | `ct_cleanup()` | Clean up containers and images |
| `ct_build_image_and_parse_id` | `ct_build_image_and_parse_id()` | Build image and extract ID |
| `ct_container_running` | `ct_container_running()` | Check if container is running |
| `ct_container_exists` | `ct_container_exists()` | Check if container exists |
| `ct_create_container` | `ct_create_container()` | Create new container |
| `ct_pull_image` | `ct_pull_image()` | Pull container image |
| `ct_get_cid` | `ct_get_cid()` | Get container ID from file |
| `ct_get_cip` | `ct_get_cip()` | Get container IP address |
| `ct_wait_for_cid` | `ct_wait_for_cid()` | Wait for container ID file |
| `ct_show_results` | `ct_show_results()` | Display test results |
| `ct_enable_cleanup` | `ct_enable_cleanup()` | Enable cleanup handlers |
| `ct_test_response` | `ct_test_response()` | Test HTTP responses |
| `ct_npm_works` | `ct_npm_works()` | Test npm functionality |
| `ct_binary_found_from_df` | `ct_binary_found_from_df()` | Test binary availability |
| `ct_check_exec_env_vars` | `ct_check_exec_env_vars()` | Check environment variables |
| `ct_random_string` | `ct_random_string()` | Generate random strings |
| `ct_timestamp_s` | `ct_timestamp_s()` | Get Unix timestamp |
| `ct_assert_cmd_success` | `ct_assert_cmd_success()` | Assert command succeeds |
| `ct_assert_cmd_failure` | `ct_assert_cmd_failure()` | Assert command fails |

## Usage Examples

### Basic Usage

```python
from container_test_lib import ContainerTestLib

# Create instance
ct = ContainerTestLib()

# Initialize testing environment
ct.ct_init()

# Set image name
ct.image_name = "registry.redhat.io/rhel8/nodejs-16"

# Pull image
ct.ct_pull_image(ct.image_name)

# Create container
ct.ct_create_container("test_container", "sleep 60")

# Get container IP
ip = ct.ct_get_cip("test_container")

# Test HTTP response
success = ct.ct_test_response(f"http://{ip}:8080", 200, "Welcome")

# Cleanup
ct.ct_cleanup()
```

### Using Global Functions (Backward Compatibility)

```python
from container_test_lib import ct_init, ct_cleanup, ct_show_results

# Initialize
ct_init()

# Your tests here...

# Show results and cleanup
ct_show_results("my-image:latest")
ct_cleanup()
```

### Advanced Testing

```python
from container_test_lib import ContainerTestLib

ct = ContainerTestLib()
ct.ct_init()

# Test environment variables
if ct.ct_check_exec_env_vars():
    print("Environment variables OK")

# Test npm functionality  
if ct.ct_npm_works("node:16"):
    print("NPM works correctly")

# Test binary availability
if ct.ct_binary_found_from_df("node", "/usr/bin"):
    print("Node binary found")

# Run test suite
def test_basic():
    return True

def test_advanced():
    return True

test_set = [test_basic, test_advanced]
ct.ct_run_tests_from_testset("myapp", test_set, "myimage:latest")

ct.ct_cleanup()
```

## Environment Variables

The Python version supports the same environment variables as the shell version:

- `UNSTABLE_TESTS`: Space-separated list of unstable test names
- `IGNORE_UNSTABLE_TESTS`: Set to ignore unstable test failures  
- `NPM_REGISTRY`: NPM registry URL for testing
- `DEBUG`: Enable debug output
- `EXPECTED_EXIT_CODE`: Expected container exit code (default: 0)

## Integration with Existing Codebase

The Python version integrates seamlessly with the existing `container_ci_suite` modules:

- Uses `PodmanCLIWrapper` for container operations
- Leverages utility functions from `utils.py`
- Follows existing logging patterns
- Maintains compatibility with existing test patterns

## Fallback Mode

When `container_ci_suite` modules are not available, the library provides fallback implementations of essential functions, making it suitable for standalone usage.

## Testing

A comprehensive test suite is provided in `test_container_lib.py`:

```bash
python3 test_container_lib.py
```

This tests:
- Basic initialization and cleanup
- Utility functions
- Command assertion functions
- Environment handling
- Resource management

## Migration Guide

To migrate from shell to Python:

1. **Replace shell imports**:
   ```bash
   # Old
   source container-test-lib.sh
   ```
   
   ```python
   # New
   from container_test_lib import ContainerTestLib
   ct = ContainerTestLib()
   ```

2. **Update function calls**:
   ```bash
   # Old
   ct_init
   ct_create_container "test" "sleep 60"
   ```
   
   ```python
   # New
   ct.ct_init()
   ct.ct_create_container("test", "sleep 60")
   ```

3. **Handle return values**:
   ```bash
   # Old
   if ct_pull_image "$IMAGE_NAME"; then
       echo "Success"
   fi
   ```
   
   ```python
   # New
   if ct.ct_pull_image(image_name):
       print("Success")
   ```

## Benefits of Python Version

1. **Better Error Handling**: Proper exception handling with stack traces
2. **Type Safety**: Full type hints for better development experience
3. **Integration**: Seamless integration with existing Python codebase
4. **Maintainability**: Object-oriented design for easier maintenance
5. **Testing**: Better unit testing capabilities
6. **Documentation**: Comprehensive docstrings and type information
7. **IDE Support**: Better IDE integration with autocomplete and refactoring

## Compatibility

The Python version maintains full functional compatibility with the shell version while providing additional benefits. All original test patterns and workflows continue to work with minimal changes.
