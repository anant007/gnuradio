# GNU Radio vcpkg + Radioconda Setup Guide

## Overview

This guide explains how to build GNU Radio using **vcpkg for C++ libraries** while keeping **Radioconda for Python dependencies**. This hybrid approach gives you the best of both worlds.

## Recommended Approach: vcpkg + Radioconda Integration

### Why This Hybrid Approach?

✅ **Use vcpkg for C++ libraries:**
- Boost, FFTW, VOLK, spdlog, GMP, etc.
- Better control over C++ dependency versions
- Cross-platform reproducible builds
- Easy to manage optional features (Qt, UHD, SoapySDR, etc.)

✅ **Use Radioconda for Python:**
- Python interpreter and core packages (numpy, scipy, matplotlib)
- Python-specific RF tools (PyQt5, pyqtgraph, pyzmq)
- Already optimized for SDR workflows
- Community-tested configurations

### Prerequisites

1. **Install Radioconda** (if not already installed):
   ```bash
   # Download from: https://github.com/ryanvolz/radioconda
   # Or if already installed, activate it:
   conda activate base  # or your radioconda environment name
   ```

2. **Install vcpkg**:
   ```bash
   git clone https://github.com/microsoft/vcpkg.git ~/vcpkg
   ~/vcpkg/bootstrap-vcpkg.sh
   ```

3. **Verify Radioconda Python packages**:
   ```bash
   conda list | grep -E "numpy|mako|pyyaml|lxml|pygobject|pyqt|packaging"
   ```

   If missing any, install them:
   ```bash
   conda install numpy mako pyyaml lxml pygobject pyqt packaging \
                 matplotlib-base scipy pyqtgraph pyzmq setuptools click \
                 click-plugins jsonschema
   ```

### Build Configuration

#### Option 1: Using CMake Directly

```bash
# Activate your Radioconda environment
conda activate base  # or your environment name

# Configure GNU Radio with vcpkg toolchain
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_MANIFEST_MODE=ON \
  -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq;uhd;soapy;sndfile" \
  -DPython3_EXECUTABLE=$(which python) \
  -DPython3_ROOT_DIR=$CONDA_PREFIX \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX

# Build
cmake --build build -j$(nproc)

# Install
cmake --build build --target install
```

#### Option 2: Using CMakePresets.json (Recommended)

Create a `CMakePresets.json` file (see example below) and use:

```bash
conda activate base
cmake --preset vcpkg-radioconda
cmake --build --preset vcpkg-radioconda-build
```

### CMakePresets.json Example

```json
{
  "version": 3,
  "configurePresets": [
    {
      "name": "vcpkg-radioconda",
      "displayName": "vcpkg + Radioconda Build",
      "description": "Build with vcpkg C++ libs and Radioconda Python",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "$env{HOME}/vcpkg/scripts/buildsystems/vcpkg.cmake",
        "VCPKG_MANIFEST_MODE": "ON",
        "VCPKG_MANIFEST_FEATURES": "qtgui;audio;zeromq;sndfile",
        "CMAKE_BUILD_TYPE": "Release",
        "CMAKE_INSTALL_PREFIX": "$env{CONDA_PREFIX}",
        "Python3_EXECUTABLE": "$env{CONDA_PREFIX}/bin/python",
        "Python3_ROOT_DIR": "$env{CONDA_PREFIX}"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "vcpkg-radioconda-build",
      "configurePreset": "vcpkg-radioconda"
    }
  ]
}
```

### Selecting vcpkg Features

Edit the features list based on what you need:

- **qtgui**: Qt-based GUI components (requires Qt5, Qwt)
- **audio**: Audio I/O (PortAudio, ALSA, JACK)
- **zeromq**: ZeroMQ messaging
- **uhd**: USRP Hardware Driver support
- **soapy**: SoapySDR support
- **iio**: Industrial I/O (PlutoSDR, etc.)
- **vocoder**: Voice codecs (Codec2, GSM)
- **wavelet**: Wavelet transforms
- **fec**: Forward error correction with GSL
- **video-sdl**: SDL video support
- **sndfile**: WAV file I/O
- **controlport**: Remote control via Thrift
- **testing**: Build unit tests
- **full**: Enable everything

Example for minimal build (no GUI):
```bash
-DVCPKG_MANIFEST_FEATURES="audio;zeromq;sndfile"
```

Example for full-featured build:
```bash
-DVCPKG_MANIFEST_FEATURES="full"
```

### How vcpkg and Radioconda Coexist

1. **C++ Libraries (from vcpkg)**:
   - Installed to `vcpkg_installed/<triplet>/`
   - CMake finds them via the vcpkg toolchain file
   - Examples: Boost, FFTW, VOLK, spdlog, Qt5, UHD

2. **Python Packages (from Radioconda)**:
   - Installed to `$CONDA_PREFIX/lib/python3.x/site-packages/`
   - GNU Radio Python modules install alongside them
   - Examples: numpy, scipy, PyQt5, matplotlib

3. **GNU Radio itself**:
   - C++ libraries → `$CONDA_PREFIX/lib/`
   - Python bindings → `$CONDA_PREFIX/lib/python3.x/site-packages/gnuradio/`
   - Headers → `$CONDA_PREFIX/include/gnuradio/`

### Important Notes

- **Python version**: Ensure vcpkg uses the same Python version as Radioconda
- **ABI compatibility**: By installing to `$CONDA_PREFIX`, everything uses the same C++ standard library
- **PATH**: Keep your Radioconda environment activated during build and runtime
- **PYTHONPATH**: Should automatically include GNU Radio modules when installed to `$CONDA_PREFIX`

### Troubleshooting

#### Problem: CMake can't find Python packages (numpy, pybind11)
**Solution**: Ensure Radioconda environment is activated and Python packages are installed:
```bash
conda activate base
python -c "import numpy, pybind11; print('OK')"
```

#### Problem: vcpkg wants to build Python
**Solution**: Let it build pybind11 (C++ library), but make sure `Python3_EXECUTABLE` points to Radioconda:
```bash
-DPython3_EXECUTABLE=$(which python)
```

#### Problem: Runtime library conflicts
**Solution**: Install GNU Radio to the same prefix as Radioconda (`$CONDA_PREFIX`) to avoid mixing library paths.

## Alternative: Pure vcpkg (Without Conda)

If you want to abandon Radioconda entirely and use vcpkg for everything:

### Pros:
- Single dependency manager
- Fully reproducible C++ builds
- Easier for CI/CD pipelines

### Cons:
- vcpkg's Python ecosystem is less mature
- Missing some RF-specific Python packages
- Lose Radioconda's SDR-optimized environment
- Need to manually install: PyQt5, matplotlib, scipy, etc. via pip

### Setup:
```bash
# Let vcpkg manage everything
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_MANIFEST_MODE=ON \
  -DVCPKG_MANIFEST_FEATURES="full" \
  -DCMAKE_BUILD_TYPE=Release

# Install Python packages separately with pip
pip install numpy scipy matplotlib PyQt5 pyqtgraph mako pyyaml \
            lxml pygobject packaging click click-plugins jsonschema \
            pyzmq setuptools
```

**Recommendation**: ❌ **Not recommended** unless you have specific reasons. The hybrid vcpkg+Radioconda approach is better for GNU Radio development.

## Recommended Workflow

**Best practice for GNU Radio development:**

1. ✅ Use **Radioconda** for:
   - Python interpreter
   - Python packages (numpy, scipy, matplotlib, PyQt5, etc.)
   - Python-based RF tools
   - Running GNU Radio Companion (GRC)

2. ✅ Use **vcpkg** for:
   - All C++ libraries (Boost, FFTW, VOLK, spdlog, etc.)
   - Optional C++ features (Qt5, UHD, SoapySDR, Codec2, etc.)
   - Reproducible C++ dependency versions

3. ✅ Configure CMake to use both:
   - Point to vcpkg toolchain: `-DCMAKE_TOOLCHAIN_FILE`
   - Point to Radioconda Python: `-DPython3_EXECUTABLE`
   - Install to Radioconda prefix: `-DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX`

This gives you the reliability of vcpkg for C++ dependencies while leveraging Radioconda's excellent SDR/RF Python ecosystem.

## Quick Start Commands

```bash
# 1. Activate Radioconda
conda activate base

# 2. Install Python dependencies (if needed)
conda install numpy scipy matplotlib pyqt mako pyyaml packaging

# 3. Configure with vcpkg
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_MANIFEST_FEATURES="qtgui;audio;zeromq;sndfile" \
  -DPython3_EXECUTABLE=$(which python) \
  -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX

# 4. Build and install
cmake --build build -j$(nproc)
cmake --build build --target install

# 5. Test
python -c "import gnuradio; print(gnuradio.version())"
gnuradio-companion
```

## Summary

✅ **Recommended**: vcpkg (C++) + Radioconda (Python)
- Best integration with existing Radioconda environment
- Leverage both ecosystems' strengths
- Most flexible for GNU Radio development

❌ **Not Recommended**: Pure vcpkg without conda
- Lose Radioconda's SDR-optimized tools
- More manual Python package management
- Less community support for this configuration
