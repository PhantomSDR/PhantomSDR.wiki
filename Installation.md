# Install dependencies
Optional dependencies such as cuFFT or clFFT can be installed too.
## Ubuntu Prerequisites
```
apt install build-essential cmake pkg-config meson libfftw3-dev libwebsocketpp-dev libflac++-dev zlib1g-dev libzstd-dev libboost-all-dev libopus-dev
```

## Fedora Prerequisites
```
dnf install g++ meson cmake fftw3-devel websocketpp-devel flac-devel zlib-devel boost-devel libzstd-devel opus-devel
```


# Build the binary
```
git clone --recursive https://github.com/PhantomSDR/PhantomSDR.git
cd PhantomSDR
meson build --optimization 3
meson compile -C build
```

# Run the binary
The binary is now at the folder `PhantomSDR/build/spectrumserver`