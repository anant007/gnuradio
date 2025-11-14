# GNU Radio: vcpkg Hybrid Approach (Advanced)

## When to Use This

Only use this approach if you need:
- A **newer version** of a library than Radioconda provides
- A library that **Radioconda doesn't have**
- Specific library features/configurations not in Radioconda

**Warning**: This is more complex and can cause library conflicts if not done carefully!

## The Library Conflict Problem

When both Radioconda and vcpkg provide the same library:

```
Radioconda: $CONDA_PREFIX/lib/libboost_system.so.1.74
vcpkg:      vcpkg_installed/.../lib/libboost_system.so.1.82
```

At runtime, the dynamic linker may load the **wrong version**, causing crashes.

## Solution 1: Use ONLY vcpkg for Conflicting Libraries

**Strategy**: If you use vcpkg for a library, **remove it from Radioconda**.

```bash
# Example: Use vcpkg's Boost instead of Radioconda's
conda remove boost libboost-devel --force

# Then build with vcpkg providing Boost
cmake -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake ...
```

**Pros**: No conflicts - each library has single source
**Cons**: Breaks other Radioconda packages that depend on Boost

## Solution 2: Install to Separate Prefix with RPATH

**Strategy**: Install GNU Radio to a **separate location**, not into `$CONDA_PREFIX`.

### Configuration:

```bash
conda activate base

cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq" \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$HOME/gnuradio-install \
  -DCMAKE_INSTALL_RPATH_USE_LINK_PATH=ON \
  -DCMAKE_BUILD_RPATH_USE_ORIGIN=ON \
  -DCMAKE_INSTALL_RPATH="$HOME/gnuradio-install/lib;$(pwd)/vcpkg_installed/x64-linux/lib" \
  -DPython3_EXECUTABLE=$CONDA_PREFIX/bin/python \
  -DPython3_ROOT_DIR=$CONDA_PREFIX \
  -DPython3_SITELIB=$CONDA_PREFIX/lib/python3.11/site-packages
```

### Key Points:

1. **Separate install prefix**: `$HOME/gnuradio-install` instead of `$CONDA_PREFIX`
2. **RPATH configuration**: Ensures GNU Radio finds vcpkg libraries first
3. **Python still from Radioconda**: Best of both worlds
4. **Python modules install to Radioconda**: Set `Python3_SITELIB` explicitly

### After install:

```bash
# Add GNU Radio to your PATH
export PATH=$HOME/gnuradio-install/bin:$PATH
export LD_LIBRARY_PATH=$HOME/gnuradio-install/lib:$LD_LIBRARY_PATH

# Test
python -c "import gnuradio; print(gnuradio.version())"
```

**Pros**: Clean separation, no conflicts
**Cons**: Need to manage PATH/LD_LIBRARY_PATH manually

## Solution 3: Selective vcpkg (Minimal Overlap)

**Strategy**: Use vcpkg **only for libraries Radioconda doesn't have**.

### Step 1: Check what Radioconda provides

```bash
conda list | grep -E "boost|fftw|volk|qt|uhd|zeromq"
```

### Step 2: Create minimal vcpkg.json

Only include libraries **missing** from Radioconda:

```json
{
  "name": "gnuradio-minimal-vcpkg",
  "version": "1.0.0",
  "dependencies": [
    // Only include libraries NOT in Radioconda
    // Example: if Radioconda's Qt is too old
    {
      "name": "qt5",
      "version>=": "5.15.0"
    }
  ]
}
```

### Step 3: Use Radioconda for everything else

```bash
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DCMAKE_PREFIX_PATH=$CONDA_PREFIX \
  -DCMAKE_FIND_ROOT_PATH="$CONDA_PREFIX;$(pwd)/vcpkg_installed/x64-linux" \
  -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX
```

This tells CMake to look in **both** Radioconda and vcpkg, preferring vcpkg for explicit dependencies.

**Pros**: Minimal duplication
**Cons**: Complex, requires careful dependency tracking

## Solution 4: vcpkg Overlay Ports

**Strategy**: Use vcpkg's overlay feature to build **only specific versions**.

### Example: Newer Boost from vcpkg, everything else from Radioconda

```bash
# Create overlay port for just Boost
mkdir -p vcpkg-overlays/boost

# Copy boost port from vcpkg
cp -r ~/vcpkg/ports/boost vcpkg-overlays/

# Build with overlay
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_OVERLAY_PORTS=$(pwd)/vcpkg-overlays \
  -DVCPKG_MANIFEST_MODE=OFF \
  -DCMAKE_PREFIX_PATH=$CONDA_PREFIX \
  ...

# Manually install just Boost from vcpkg
~/vcpkg/vcpkg install boost:x64-linux --overlay-ports=./vcpkg-overlays
```

**Pros**: Surgical control over specific libraries
**Cons**: Most complex approach

## Debugging Library Conflicts

### Check what libraries are loaded:

```bash
# See what a binary is linked against
ldd $CONDA_PREFIX/bin/gnuradio-companion

# At runtime, see what gets loaded
LD_DEBUG=libs python -c "import gnuradio" 2>&1 | grep libboost
```

### Check for symbol conflicts:

```bash
# List symbols in a library
nm -D $CONDA_PREFIX/lib/libgnuradio-runtime.so | grep boost

# Check version information
objdump -p $CONDA_PREFIX/lib/libgnuradio-runtime.so | grep NEEDED
```

### Force library path order:

```bash
# Ensure vcpkg libraries are found first
export LD_LIBRARY_PATH=$(pwd)/vcpkg_installed/x64-linux/lib:$CONDA_PREFIX/lib

# Or use LD_PRELOAD for specific libraries
export LD_PRELOAD=/path/to/vcpkg/libboost_system.so
```

## Recommendation

**For 95% of users**: Don't use vcpkg! See `BUILD_WITH_RADIOCONDA.md`

**If you MUST use vcpkg**: Use **Solution 2** (separate prefix with RPATH)
- Cleanest separation
- No library conflicts
- Explicit about what comes from where

**Only for experts**: Solutions 3 or 4 (selective/overlay)
- Requires deep understanding of linker behavior
- High maintenance
- Easy to break with updates

## Summary

| Approach | Complexity | Safety | When to Use |
|----------|-----------|--------|-------------|
| Pure Radioconda | ⭐ Low | ✅ Safe | **Default choice** |
| vcpkg (separate prefix) | ⭐⭐ Medium | ✅ Safe | Need newer libraries |
| Selective vcpkg | ⭐⭐⭐ High | ⚠️ Risky | Missing libraries only |
| vcpkg overlays | ⭐⭐⭐⭐ Expert | ⚠️ Risky | Specific version control |

**Bottom line**: If Radioconda has what you need, use it! Only add vcpkg complexity when absolutely necessary.
