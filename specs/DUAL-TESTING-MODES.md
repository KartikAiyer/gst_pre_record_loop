# Implementation Details: Dual Testing Modes

## Overview

The CI infrastructure now supports two testing modes controlled by the `PREREC_TEST_INSTALLED` environment variable:

- **Development Mode** (default, `PREREC_TEST_INSTALLED=0`): Tests plugin from build directory
- **Installation Mode** (`PREREC_TEST_INSTALLED=1`): Tests plugin after installation to system GStreamer plugins directory

## Changes Made

### 1. CI Script (`.ci/run-tests.sh`)

**New Variables:**
- `TEST_INSTALLED="${PREREC_TEST_INSTALLED:-0}"`: Reads environment variable, defaults to 0 (dev mode)
- Mode detection logging at script startup

**Enhanced `configure_build_test()` function:**
```bash
if [[ "$TEST_INSTALLED" == "1" ]]; then
    # Installation testing mode
    cmake --install "${build_dir}" --verbose
    gst_plugins_dir=$(grep -E "^GST_PLUGINS_INSTALL_DIR:" "${build_dir}/CMakeCache.txt" | cut -d= -f2)
    # Verify plugin file exists
else
    # Development mode
    gst_plugins_dir="$ROOT_DIR/build/${upper_dir}/gstprerecordloop"
fi
```

**Key Implementation Details:**

1. **Plugin Discovery:**
   - Parses CMake cache to find `GST_PLUGINS_INSTALL_DIR` (set during configure phase)
   - Installation mode: reads from cache, verifies file exists
   - Development mode: uses build directory directly

2. **Platform Detection:**
   ```bash
   local lib_ext=".so"
   if [[ "$OSTYPE" == "darwin"* ]]; then
     lib_ext=".dylib"
   fi
   ```
   - Detects macOS (`.dylib`) vs Linux (`.so`)
   - Verifies correct plugin file exists before testing

3. **Error Handling:**
   - Fails if CMake cache doesn't contain `GST_PLUGINS_INSTALL_DIR`
   - Fails if plugin file not found at install location
   - Clear error messages for debugging

4. **GST_PLUGIN_PATH Setup:**
   - Installation mode: `export GST_PLUGIN_PATH="${gst_plugins_dir}:${GST_PLUGIN_PATH:-}"`
   - Development mode: `export GST_PLUGIN_PATH="${build_dir}/gstprerecordloop:${GST_PLUGIN_PATH:-}"`
   - Preserves existing GST_PLUGIN_PATH for multi-plugin scenarios

### 2. GitHub Actions Workflow (`.github/workflows/ci.yml`)

**Changes:**
- Added `PREREC_TEST_INSTALLED: 1` to environment for both Linux and macOS jobs
- Enables installation testing in CI while keeping development mode as default locally

**Linux Job:**
```yaml
- name: Run CI test script
  env:
    ENFORCE_STYLE: 1
    PREREC_TEST_INSTALLED: 1  # ← NEW: Enable installation testing
  run: |
    chmod +x .ci/run-tests.sh
    bash .ci/run-tests.sh
```

**macOS Job:**
```yaml
- name: Run CI test script
  env:
    ENFORCE_STYLE: 1
    PREREC_TEST_INSTALLED: 1  # ← NEW: Enable installation testing
  run: |
    chmod +x .ci/run-tests.sh
    bash .ci/run-tests.sh
```

### 3. CMake Infrastructure (Pre-existing)

The following CMake setup was already in place and enables this functionality:

**Root CMakeLists.txt:**
- `GST_PLUGINS_INSTALL_DIR` variable with platform-aware defaults
- Auto-detection via `pkg-config` on Linux
- User override support via `-DGST_PLUGINS_INSTALL_DIR=<path>`

**Plugin CMakeLists.txt:**
```cmake
install(TARGETS gstprerecordloop LIBRARY DESTINATION "${GST_PLUGINS_INSTALL_DIR}")
```
- Installs plugin library to detected/specified location

## Workflow Comparison

### Development Mode Flow
```
1. Configure (CMake preset)
   ├─ Detects GST_PLUGINS_INSTALL_DIR (for reference only)
   └─ Sets CMAKE_BUILD_TYPE

2. Build (cmake --build)
   └─ Creates libgstprerecordloop.so/dylib in build/Debug/gstprerecordloop/

3. Style Check (clang-format, once)
   └─ No dependencies on testing mode

4. Set GST_PLUGIN_PATH
   └─ Points to build/Debug/gstprerecordloop/

5. Verify Plugin (gst-inspect)
   ├─ Uses GST_PLUGIN_PATH from step 4
   └─ Finds plugin in build directory

6. Run Tests (ctest)
   ├─ Inherits GST_PLUGIN_PATH from step 4
   └─ Tests use freshly compiled plugin
```

### Installation Mode Flow
```
1. Configure (CMake preset)
   ├─ Detects GST_PLUGINS_INSTALL_DIR
   └─ Sets CMAKE_BUILD_TYPE

2. Build (cmake --build)
   └─ Creates libgstprerecordloop.so/dylib in build/Debug/gstprerecordloop/

3. Style Check (clang-format, once)
   └─ No dependencies on testing mode

4. Install Plugin
   ├─ Runs cmake --install --verbose
   ├─ Copies plugin to GST_PLUGINS_INSTALL_DIR
   └─ Verifies file exists before continuing

5. Set GST_PLUGIN_PATH
   └─ Points to GST_PLUGINS_INSTALL_DIR from CMake cache

6. Verify Plugin (gst-inspect)
   ├─ Uses GST_PLUGIN_PATH from step 5
   └─ Finds plugin in system/Homebrew location

7. Run Tests (ctest)
   ├─ Inherits GST_PLUGIN_PATH from step 5
   └─ Tests use installed plugin
```

## Critical Code Sections

### 1. Mode Detection (top of script)
```bash
TEST_INSTALLED="${PREREC_TEST_INSTALLED:-0}"

if [[ "$TEST_INSTALLED" == "1" ]]; then
  echo "[CI] Testing mode: INSTALLED (plugin will be installed before testing)"
else
  echo "[CI] Testing mode: DEVELOPMENT (using plugin from build directory)"
fi
```

### 2. Installation Branch
```bash
if [[ "$TEST_INSTALLED" == "1" ]]; then
    echo "[CI] == ${preset}: installing plugin =="
    cmake --install "${build_dir}" --verbose
    gst_plugins_dir=$(grep -E "^GST_PLUGINS_INSTALL_DIR:" "${build_dir}/CMakeCache.txt" | cut -d= -f2)
    # ... validation and verification ...
else
    gst_plugins_dir="$ROOT_DIR/build/${upper_dir}/gstprerecordloop"
fi
```

### 3. Plugin Verification
```bash
local plugin_file="${gst_plugins_dir}/libgstprerecordloop${lib_ext}"
if [[ ! -f "$plugin_file" ]]; then
  echo "[CI][ERROR] Plugin not found at expected location: $plugin_file" >&2
  return 1
fi
```

## Environment Variable Specification

**Variable Name:** `PREREC_TEST_INSTALLED`

**Type:** String (boolean-like)

**Values:**
- `0` or unset: Development mode (default)
- `1`: Installation mode

**Scope:** Process environment (set by workflow, read by script)

**Default:** `0` (development mode)

**Example Usage:**

```bash
# Default (development)
bash .ci/run-tests.sh

# Explicit development
PREREC_TEST_INSTALLED=0 bash .ci/run-tests.sh

# Installation mode
PREREC_TEST_INSTALLED=1 bash .ci/run-tests.sh
```

## Testing the Implementation

### Local Development (default mode)
```bash
# Should use build directory plugin
bash .ci/run-tests.sh

# Expected output:
# [CI] Testing mode: DEVELOPMENT (using plugin from build directory)
# ...
# [CI] GST_PLUGIN_PATH set to: /path/to/gst_my_filter/build/Debug/gstprerecordloop:...
```

### Local Installation Testing (explicit opt-in)
```bash
# Install plugin to system GStreamer directory
PREREC_TEST_INSTALLED=1 bash .ci/run-tests.sh

# Expected output:
# [CI] Testing mode: INSTALLED (plugin will be installed before testing)
# [CI] == debug: installing plugin ==
# ...
# [CI] ✓ Plugin installed successfully at: /opt/homebrew/lib/gstreamer-1.0/libgstprerecordloop.dylib
# [CI] GST_PLUGIN_PATH set to: /opt/homebrew/lib/gstreamer-1.0:...
```

### CI (GitHub Actions)
- Automatically sets `PREREC_TEST_INSTALLED=1` for both Linux and macOS
- Verifies complete install path in CI pipelines
- Developers can still use default mode locally

## Backward Compatibility

✅ **Fully backward compatible**
- Default behavior (development mode) unchanged for local development
- Existing scripts and documentation still work
- No breaking changes to CMake or test infrastructure
- CI-only feature controlled by environment variable

## Future Enhancements

Possible improvements for later:

1. **Cache plugin installation directory** to avoid repeated installs during bisection
2. **Separate install validation job** to test only the install path without full test suite
3. **Performance metrics** comparing dev vs install mode test execution time
4. **Multi-plugin scenarios** with installation mode to test plugin co-location
5. **Uninstall verification** to ensure clean plugin removal
