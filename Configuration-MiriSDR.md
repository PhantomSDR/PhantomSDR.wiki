Use miri_sdr from https://github.com/ericek111/libmirisdr-5

Example command: Change to `-T 1` for SDRPlay devices.
```
miri_sdr -m 252 -e 2 -s 10000000 -f 435000000 -T 0 - | build/spectrumserver --config config-miri.toml
```
Example config.toml
```
[server]
port=9002 # Server port
html_root="html-svelte/dist/" # HTML files to be hosted
otherusers=1 # Send where other users are listening, 0 to disable
threads=1

[register] # Register with the server
enable=false # Set to true to publish the server
name="Name"
antenna="Antenna"
description="Description"
url="" # Custom URL, if not server assigns http://ip:port
password="" # Secret ID/password to register, ensures only you can update the details, if left blank a random ID is generated

[limits]
audio=1000
waterfall=1000
events=1000

[input]
sps=10000000 # Input Sample Rate
fft_size=1048576 # FFT bins
frequency=435000000 # Baseband frequency
signal="iq" # real or iq
accelerator="none" # Accelerator: none, cuda, opencl
audio_sps=48000 # Audio Sample Rate
audio_compression="flac" # flac or opus
waterfall_size=2048
waterfall_compression="zstd" # zstd or av1


[input.driver]
name="stdin" # Driver name
format="s16" # Sample format: u8, s8, u16, s16, u32, s32, f32, f64

[input.defaults]
frequency=433500000 # Default frequency to show user
modulation="FM" # Default modulation
```