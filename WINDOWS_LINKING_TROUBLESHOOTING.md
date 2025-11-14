# Windows Linking Error Troubleshooting

## Common Linking Errors on Windows

### 1. Unresolved External Symbols (Missing Library References)

**Error looks like:**
```
error LNK2019: unresolved external symbol "..." referenced in function "..."
LINK : fatal error LNK1120: X unresolved externals
```

**Common Causes:**

#### A) Boost linking issues
```
unresolved external symbol "boost::system::..."
unresolved external symbol "boost::thread::..."
```

**Solution:** Ensure Boost is found properly
```powershell
# Check if vcpkg installed Boost
dir vcpkg_installed\x64-windows\lib | Select-String "boost"

# Verify CMake found Boost
cmake --build build --target help | Select-String "boost"
```

If Boost isn't found, explicitly set:
```powershell
cmake -B build `
  -DBoost_ROOT="vcpkg_installed\x64-windows" `
  -DBoost_INCLUDE_DIR="vcpkg_installed\x64-windows\include" `
  -DBoost_LIBRARY_DIR="vcpkg_installed\x64-windows\lib"
```

#### B) FFTW linking issues
```
unresolved external symbol "fftwf_plan_dft_1d"
unresolved external symbol "fftwf_execute"
```

**Solution:** vcpkg should provide FFTW3
```powershell
# Verify FFTW is installed
dir vcpkg_installed\x64-windows\lib\fftw*.lib

# If missing, manually install:
C:\vcpkg\vcpkg install fftw3:x64-windows
```

#### C) VOLK linking issues
```
unresolved external symbol "volk_get_alignment"
unresolved external symbol "volk_malloc"
```

**Solution:** VOLK might not be in vcpkg by default
```powershell
# Check if volk port exists in vcpkg
C:\vcpkg\vcpkg search volk

# If not available, you have two options:

# Option 1: Use Radioconda's VOLK (if available on Windows)
conda install -c conda-forge volk

# Then point CMake to it:
cmake -DVOLK_ROOT="$env:CONDA_PREFIX\Library" ...

# Option 2: Build VOLK from source
git clone https://github.com/gnuradio/volk
cd volk
cmake -B build -DCMAKE_INSTALL_PREFIX="$env:CONDA_PREFIX\Library"
cmake --build build --config Release
cmake --build build --target install
```

#### D) Python/pybind11 linking issues
```
unresolved external symbol "PyInit_..."
unresolved external symbol "Py_IncRef"
```

**Solution:** Ensure Python libraries are linked
```powershell
# Verify Python is found
cmake -LH build | Select-String "Python3"

# Should show:
# Python3_EXECUTABLE:FILEPATH=C:/Users/.../radioconda3/python.exe
# Python3_INCLUDE_DIRS:PATH=C:/Users/.../radioconda3/include
# Python3_LIBRARIES:FILEPATH=C:/Users/.../radioconda3/libs/python311.lib

# If not found:
cmake -DPython3_EXECUTABLE="$env:CONDA_PREFIX\python.exe" `
      -DPython3_ROOT_DIR="$env:CONDA_PREFIX"
```

### 2. Runtime Library Mismatch

**Error looks like:**
```
error LNK2038: mismatch detected for '_ITERATOR_DEBUG_LEVEL': value '0' doesn't match value '2'
error LNK2038: mismatch detected for 'RuntimeLibrary': value 'MD_DynamicRelease' doesn't match 'MDd_DynamicDebug'
```

**Cause:** Mixing Debug and Release builds, or static vs dynamic runtime

**Solution:**
```powershell
# Ensure consistent build type
cmake -DCMAKE_BUILD_TYPE=Release ...  # For single-config generators
cmake --build build --config Release   # For multi-config (VS)

# Ensure consistent runtime
# vcpkg uses dynamic runtime by default
# Check triplet: vcpkg_installed\x64-windows\x64-windows.cmake

# If needed, use custom triplet:
# Create x64-windows-static.cmake in vcpkg\triplets\community\
cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static ...
```

### 3. Missing DLL Export/Import Declarations

**Error looks like:**
```
warning LNK4217: symbol '...' defined in '...' is imported by '...' in function '...'
error LNK2001: unresolved external symbol "__declspec(dllimport) ..."
```

**Cause:** Windows requires explicit DLL export/import declarations

**Solution:** Usually handled by GNU Radio's CMake, but if you see this:
```powershell
# Ensure proper compiler definitions
cmake -DGNURADIO_DLL=ON `
      -DGNURADIO_BUILD_SHARED_LIBS=ON ...
```

### 4. Library Order Issues

**Error looks like:**
```
error LNK2001: unresolved external symbol (in a specific order)
```

**Cause:** Libraries must be linked in dependency order on Windows

**Solution:** CMake usually handles this, but you can force order:
```cmake
# In CMakeLists.txt
target_link_libraries(my_target
  gnuradio::gnuradio-runtime
  gnuradio::gnuradio-pmt
  Boost::system
  Boost::thread
)
```

## Diagnostic Steps

### Step 1: Check What vcpkg Installed

```powershell
# List all installed packages
C:\vcpkg\vcpkg list

# Should see:
# boost:x64-windows
# fftw3:x64-windows
# spdlog:x64-windows
# mpir:x64-windows (Windows GMP alternative)
# pybind11:x64-windows
```

### Step 2: Check CMake Configuration

```powershell
# After running cmake, check the cache
cmake -L build | Select-String "Boost|FFTW|VOLK|Python"

# Look for:
# Boost_FOUND=TRUE
# FFTW3F_FOUND=TRUE
# VOLK_FOUND=TRUE
# Python3_FOUND=TRUE
```

### Step 3: Check Linker Input

```powershell
# Build with verbose output
cmake --build build --config Release -v

# Look for link commands, should include:
# boost_system-vc143-mt-x64-1_82.lib
# fftw3f.lib
# volk.lib
# python311.lib
```

### Step 4: Check Import Library Existence

```powershell
# Verify .lib files exist
dir build\gr-blocks\lib\Release\*.lib
dir vcpkg_installed\x64-windows\lib\*.lib

# Verify .dll files exist
dir vcpkg_installed\x64-windows\bin\*.dll
```

## Library-Specific Solutions

### VOLK (Common Issue on Windows)

VOLK might not be in vcpkg. Solutions:

**Option 1: Use conda-forge VOLK**
```powershell
conda install -c conda-forge volk

# Point CMake to it
cmake -DVOLK_ROOT="$env:CONDA_PREFIX\Library" `
      -DCMAKE_PREFIX_PATH="$env:CONDA_PREFIX\Library;$env:CMAKE_PREFIX_PATH"
```

**Option 2: Build VOLK separately**
```powershell
git clone --recursive https://github.com/gnuradio/volk.git
cd volk
mkdir build && cd build

cmake .. `
  -G "Visual Studio 17 2022" `
  -DCMAKE_INSTALL_PREFIX="$env:CONDA_PREFIX\Library" `
  -DCMAKE_BUILD_TYPE=Release

cmake --build . --config Release
cmake --build . --target install --config Release
```

**Option 3: Create vcpkg port for VOLK**
```powershell
# Create custom port (advanced)
# vcpkg\ports\volk\portfile.cmake
```

### spdlog

Should be in vcpkg, but if issues:
```powershell
C:\vcpkg\vcpkg install spdlog:x64-windows

# Ensure CMake finds it
cmake -Dspdlog_DIR="vcpkg_installed\x64-windows\share\spdlog"
```

### GMP/MPIR (Windows uses MPIR)

```powershell
# vcpkg should install MPIR automatically on Windows
C:\vcpkg\vcpkg install mpir:x64-windows

# Verify
dir vcpkg_installed\x64-windows\lib | Select-String "mpir"
```

## Complete Diagnostic Build

Run this to see detailed information:

```powershell
# Clean start
Remove-Item -Recurse -Force build, vcpkg_installed

# Activate conda
conda activate base

# Configure with verbose output
cmake -B build -S . `
  -G "Visual Studio 17 2022" `
  -A x64 `
  -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake `
  -DVCPKG_MANIFEST_MODE=ON `
  -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq;sndfile" `
  -DPython3_EXECUTABLE="$env:CONDA_PREFIX\python.exe" `
  -DPython3_ROOT_DIR="$env:CONDA_PREFIX" `
  -DCMAKE_INSTALL_PREFIX="$env:CONDA_PREFIX\Library" `
  -DCMAKE_PREFIX_PATH="$env:CONDA_PREFIX\Library" `
  -DCMAKE_VERBOSE_MAKEFILE=ON `
  --debug-output

# Build first target only to see link command
cmake --build build --target gnuradio-runtime --config Release -v 2>&1 | Tee-Object build_log.txt

# Check the log
Select-String "link|LNK" build_log.txt
```

## If All Else Fails

### Use Radioconda Libraries Only (No vcpkg)

If vcpkg integration is causing too many issues:

```powershell
# Install C++ development libraries in conda
conda install -c conda-forge `
  cmake ninja pkg-config `
  boost-cpp fftw volk spdlog mpir `
  qt-main qwt `
  zeromq cppzmq `
  pybind11

# Build without vcpkg
cmake -B build -S . `
  -G "Ninja" `
  -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_INSTALL_PREFIX="$env:CONDA_PREFIX" `
  -DCMAKE_PREFIX_PATH="$env:CONDA_PREFIX\Library" `
  -DPython3_EXECUTABLE="$env:CONDA_PREFIX\python.exe"

cmake --build build
cmake --build build --target install
```

## Next Steps

**Please provide:**
1. The exact linking error messages you're seeing
2. Output of: `C:\vcpkg\vcpkg list`
3. Output of: `cmake -L build | Select-String "Boost|FFTW|VOLK|Python"`
4. Your CMake configure command

This will help me give you a precise solution!
