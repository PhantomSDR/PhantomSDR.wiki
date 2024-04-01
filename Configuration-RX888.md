This command only works for MK2 variants for now.

Command:

Obtain rx888_stream from https://github.com/rhgndf/rx888_stream


`rx888_stream -f ../rx888_stream/SDDC_FX3.img -s 100000000 -g 50 -m high -d --pga -o - | build/spectrumserver --config config.toml`

Config (change the accelerator to the right type):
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
sps=100000000 # Input Sample Rate
fft_size=8388608 # FFT bins
fft_threads=4 # FFT threads
frequency=0 # Baseband frequency
signal="real" # real or iq
accelerator="opencl" # Accelerator: none, cuda, opencl
audio_sps=48000 # Audio Sample Rate
audio_compression="flac" # flac or opus
waterfall_size=2048
waterfall_compression="zstd" # zstd or av1


[input.driver]
name="stdin" # Driver name
format="s16" # Sample format: u8, s8, u16, s16, u32, s32, f32, f64

[input.defaults]
frequency=10000000 # Default frequency to show user
modulation="AM" # Default modulation
```

