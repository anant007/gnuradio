# GNU Radio on Windows 11 with vcpkg + Radioconda

## TL;DR for Windows Users

✅ **On Windows, using vcpkg is the RIGHT choice!**

The library conflict concerns from Linux **don't apply the same way on Windows** because:
- Windows uses DLL search paths (not `LD_LIBRARY_PATH`)
- Radioconda on Windows often lacks C++ development libraries
- vcpkg provides proper MSVC-compatible pre-built binaries
- vcpkg handles Windows paths and toolchains better

## Why vcpkg + Radioconda Works Well on Windows

### vcpkg (for C++ libraries):
- Pre-built MSVC binaries for Boost, FFTW, VOLK, Qt, etc.
- Handles Windows toolchain complexity
- Manages DLL dependencies properly
- Provides consistent library versions

### Radioconda (for Python):
- Python interpreter and packages
- numpy, scipy, matplotlib, PyQt5
- Python-based SDR tools
- Already optimized and tested

## Windows-Specific Setup

### 1. Prerequisites

**Install Build Tools:**
```powershell
# Install Visual Studio 2022 Build Tools or Community Edition
# Required components:
# - Desktop development with C++
# - Windows 10/11 SDK
# - CMake tools for Windows

# Download from: https://visualstudio.microsoft.com/downloads/
```

**Install vcpkg:**
```powershell
# In PowerShell or Developer Command Prompt
cd C:\
git clone https://github.com/microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
```

**Install Radioconda:**
```powershell
# Download Radioconda installer from:
# https://github.com/ryanvolz/radioconda/releases

# Install to default location: C:\Users\<username>\radioconda3

# Activate in PowerShell:
conda activate base
```

**Verify Python Dependencies:**
```powershell
conda activate base
conda list | Select-String "numpy|scipy|matplotlib|mako|pyyaml|pyqt"

# Install missing packages:
conda install numpy scipy matplotlib mako pyyaml packaging `
              pyqt lxml pygobject click click-plugins jsonschema pyzmq
```

### 2. Configure GNU Radio Build

**Option A: Using CMake Presets (Recommended)**

```powershell
# Activate Radioconda
conda activate base

# Configure (choose one preset):

# For standard build with GUI:
cmake --preset vcpkg-radioconda-standard

# For SDR hardware (UHD, SoapySDR, PlutoSDR):
cmake --preset vcpkg-radioconda-sdr

# For full-featured build:
cmake --preset vcpkg-radioconda-full

# Build
cmake --build --preset vcpkg-radioconda-standard --config Release

# Install
cmake --build build\vcpkg-radioconda-standard --target install --config Release
```

**Option B: Manual CMake Configuration**

```powershell
conda activate base

cmake -B build -S . `
  -G "Visual Studio 17 2022" `
  -A x64 `
  -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake `
  -DVCPKG_MANIFEST_MODE=ON `
  -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq;sndfile" `
  -DPython3_EXECUTABLE="$env:CONDA_PREFIX\python.exe" `
  -DPython3_ROOT_DIR="$env:CONDA_PREFIX" `
  -DCMAKE_INSTALL_PREFIX="$env:CONDA_PREFIX" `
  -DCMAKE_PREFIX_PATH="$env:CONDA_PREFIX"

cmake --build build --config Release -j 8
cmake --build build --target install --config Release
```

### 3. Handling DLL Dependencies on Windows

vcpkg automatically handles DLL copying in most cases, but for runtime:

**Option 1: Add vcpkg DLLs to PATH**
```powershell
# Add to your user PATH (PowerShell as Admin):
$vcpkgDllPath = "C:\path\to\gnuradio\vcpkg_installed\x64-windows\bin"
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";$vcpkgDllPath", "User")
```

**Option 2: Copy DLLs to Installation Directory**
```powershell
# vcpkg can auto-copy DLLs during installation
cmake -DVCPKG_APPLOCAL_DEPS=ON ...
```

**Option 3: Use vcpkg's toolchain features**
```powershell
# vcpkg automatically sets up DLL paths when using its toolchain
# Just make sure you run from the same environment where you built
```

## Library Conflict Resolution on Windows

Unlike Linux, Windows library conflicts are **less problematic** because:

### 1. DLL Search Order (Windows)
Windows searches for DLLs in this order:
1. Application directory (where .exe is located)
2. System directories (System32, SysWOW64)
3. Current directory
4. Directories in PATH environment variable

**Result**: vcpkg DLLs next to your executable take precedence over conda's!

### 2. Explicit DLL Loading
- Windows uses explicit paths for DLLs in many cases
- CMake sets proper RPATH equivalents on Windows
- vcpkg manages import libraries (.lib) separately from DLLs

### 3. Conda Environment Isolation
When you activate a conda environment on Windows:
```powershell
conda activate base
```
It modifies PATH but doesn't interfere with DLLs loaded from explicit paths.

## Practical Workflow

### Building:
```powershell
# 1. Open "x64 Native Tools Command Prompt for VS 2022"
#    (or Developer PowerShell)

# 2. Activate Radioconda
conda activate base

# 3. Navigate to GNU Radio source
cd C:\path\to\gnuradio

# 4. Configure with preset
cmake --preset vcpkg-radioconda-standard

# 5. Build (first time will take a while as vcpkg downloads/builds dependencies)
cmake --build --preset vcpkg-radioconda-standard --config Release

# 6. Install
cmake --build build\vcpkg-radioconda-standard --target install --config Release
```

### Running:
```powershell
# Always activate conda environment first
conda activate base

# Run GNU Radio Companion
gnuradio-companion

# Or test in Python
python -c "import gnuradio; print(gnuradio.version())"
```

## vcpkg Feature Selection for Windows

The `vcpkg.json` manifest is already configured for Windows:
- Uses **MPIR** instead of GMP (Windows-compatible)
- Includes proper Boost components for Windows (atomic, chrono)
- All features work: qtgui, audio, zeromq, uhd, soapy, etc.

**Customize features:**

Edit `vcpkg.json` or use CMake flags:
```powershell
# Minimal (no GUI):
cmake -DVCPKG_MANIFEST_FEATURES="audio;zeromq" ...

# Standard with GUI:
cmake -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq;sndfile" ...

# Full SDR:
cmake -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq;uhd;soapy;iio" ...

# Everything:
cmake -DVCPKG_MANIFEST_FEATURES="full" ...
```

## Troubleshooting Windows-Specific Issues

### Issue: CMake can't find Python from conda
**Solution:**
```powershell
# Make sure conda is activated
conda activate base

# Explicitly set Python path
cmake -DPython3_EXECUTABLE="$env:CONDA_PREFIX\python.exe" ...
```

### Issue: Missing DLLs at runtime
**Solution 1:** Run from Developer Command Prompt with conda activated
```powershell
conda activate base
gnuradio-companion
```

**Solution 2:** Copy vcpkg DLLs to install location
```powershell
# vcpkg should do this automatically with VCPKG_APPLOCAL_DEPS
# If not, manually copy from:
copy vcpkg_installed\x64-windows\bin\*.dll %CONDA_PREFIX%\Library\bin\
```

### Issue: Qt application fails to start
**Solution:** Install Qt plugins
```powershell
# Make sure vcpkg installed Qt plugins
# Check: vcpkg_installed\x64-windows\plugins\platforms\qwindows.dll

# Set Qt plugin path:
$env:QT_PLUGIN_PATH = "$env:CONDA_PREFIX\Library\plugins"
```

### Issue: Boost version mismatch
**Solution:** This is actually handled well on Windows!
- Boost DLLs have version in filename (boost_system-vc143-mt-x64-1_82.dll)
- No confusion between versions
- vcpkg and conda versions can coexist

### Issue: MSVC runtime mismatch
**Solution:** Ensure consistent MSVC runtime
```powershell
# vcpkg uses dynamic runtime by default
# Match it in vcpkg triplet:
# Edit vcpkg_installed\x64-windows\x64-windows.cmake if needed

# Or use custom triplet:
cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static ...
```

## Comparison: Windows vs Linux

| Aspect | Windows (Your Case) | Linux |
|--------|-------------------|-------|
| **Library Conflicts** | ✅ Less problematic (DLL search order) | ⚠️ Can be problematic (LD_LIBRARY_PATH) |
| **vcpkg Value** | ✅✅ High (pre-built MSVC binaries) | ⚠️ Medium (can use system packages) |
| **Radioconda C++ libs** | ❌ Limited | ✅ Comprehensive |
| **Build Complexity** | ⚠️ Requires VS Build Tools | ✅ Native gcc/clang |
| **Recommendation** | ✅ **Use vcpkg + Radioconda** | ⚠️ Consider Radioconda only |

## Recommended Configuration for Windows

```json
// In vcpkg.json - already configured for you!
{
  "dependencies": [
    "boost",           // vcpkg provides MSVC-compatible Boost
    "volk",            // Optimized kernels
    "fftw3",           // Fast Fourier Transform
    "mpir",            // Windows alternative to GMP
    "spdlog",          // Logging
    "pybind11"         // Python bindings
  ],
  "features": {
    "qtgui": ["qt5", "qwt"],
    "audio": ["portaudio"],
    "zeromq": ["zeromq", "cppzmq"],
    "uhd": ["uhd"],
    // ... more features
  }
}
```

**Why this works:**
1. vcpkg compiles everything with the same MSVC toolchain → ABI compatible
2. DLLs have explicit paths → no runtime confusion
3. Python from Radioconda → best ecosystem for SDR
4. Install to `$CONDA_PREFIX` → everything accessible

## Quick Start (Windows)

```powershell
# One-time setup
conda install ninja cmake  # If not already installed

# Every build session:
# 1. Open "Developer PowerShell for VS 2022"
conda activate base
cd C:\path\to\gnuradio

# 2. First build:
cmake --preset vcpkg-radioconda-standard
cmake --build --preset vcpkg-radioconda-standard --config Release
cmake --build build\vcpkg-radioconda-standard --target install --config Release

# 3. Run:
gnuradio-companion
```

## Summary for Windows

✅ **vcpkg + Radioconda is IDEAL for Windows because:**
- vcpkg handles MSVC complexity
- Library conflicts are minimal due to DLL search order
- Pre-built binaries save compilation time
- Radioconda provides excellent Python environment
- Best of both worlds!

❌ **Don't try to:**
- Build all C++ libraries from source manually on Windows (painful)
- Use MinGW/MSYS2 for GNU Radio (compatibility issues)
- Mix toolchains (MSVC vs MinGW) - leads to crashes

✅ **Do:**
- Use vcpkg for all C++ dependencies
- Use Radioconda for all Python dependencies
- Install GNU Radio to conda prefix
- Keep environment activated when running

This setup gives you a **production-ready GNU Radio on Windows** with minimal hassle!
