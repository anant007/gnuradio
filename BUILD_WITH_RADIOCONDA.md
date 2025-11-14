# GNU Radio Build Guide: Radioconda Native (Recommended)

## Why Not vcpkg?

Looking at your Radioconda environment, it **already provides all GNU Radio C++ dependencies**:
- Boost, FFTW, VOLK, spdlog, GMP
- Qt5, Qwt (GUI)
- UHD, SoapySDR, libiio (SDR hardware)
- ZeroMQ, Codec2, GSL, Thrift
- Python + all Python packages

**Using vcpkg on top of this would cause library conflicts!**

## Recommended Build Method

### 1. Verify Radioconda Dependencies

```bash
# Activate your environment
conda activate base  # or your radioconda env name

# Check what's installed
conda list | grep -E "boost|fftw|volk|spdlog|gmp|qt-main|qwt|uhd|soapy|zeromq"

# Install any missing dependencies
conda install -c conda-forge \
    cmake ninja pkg-config \
    boost fftw volk spdlog gmp \
    qt-main qwt \
    portaudio alsa-lib jack \
    uhd soapysdr libiio libad9361-iio \
    zeromq cppzmq \
    codec2 gsl libthrift \
    libsndfile \
    python numpy scipy matplotlib \
    pyqt mako pyyaml lxml pygobject \
    packaging click click-plugins jsonschema \
    pybind11 pybind11-abi
```

### 2. Configure GNU Radio (Traditional CMake)

```bash
cmake -B build -S . \
  -GNinja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX \
  -DCMAKE_PREFIX_PATH=$CONDA_PREFIX \
  -DPython3_EXECUTABLE=$(which python) \
  -DPython3_ROOT_DIR=$CONDA_PREFIX \
  -DENABLE_GR_QTGUI=ON \
  -DENABLE_GR_UHD=ON \
  -DENABLE_GR_ZEROMQ=ON \
  -DENABLE_GR_SOAPY=ON
```

### 3. Build and Install

```bash
cmake --build build -j$(nproc)
cmake --build build --target install
```

### 4. Test

```bash
python -c "import gnuradio; print(gnuradio.version())"
gnuradio-companion
```

## Why This Works Better

✅ **No library conflicts** - All libraries from single source (Radioconda)
✅ **ABI compatibility** - Everything built with same toolchain
✅ **Faster builds** - No vcpkg bootstrap or library building
✅ **Community support** - Standard Radioconda workflow
✅ **Easier updates** - `conda update --all`

## Common Issues

### CMake can't find a library

```bash
# Make sure CMAKE_PREFIX_PATH includes conda prefix
export CMAKE_PREFIX_PATH=$CONDA_PREFIX:$CMAKE_PREFIX_PATH

# Or explicitly tell CMake:
cmake -DCMAKE_PREFIX_PATH=$CONDA_PREFIX ...
```

### Wrong library version loaded at runtime

This shouldn't happen if everything is in Radioconda. If it does:

```bash
# Check what GNU Radio is linked against
ldd $CONDA_PREFIX/lib/libgnuradio-runtime.so

# All paths should point to $CONDA_PREFIX/lib
```

## When You Might Still Need vcpkg

Only use vcpkg if:
1. You need a **newer version** of a library than Radioconda provides
2. You need a library that **Radioconda doesn't have**
3. You want **complete control** over dependency versions

In these cases, see `VCPKG_HYBRID.md` for hybrid approach.
