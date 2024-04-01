For example, RTL-SDR with a sample rate of 2400000 and a center frequency of 145MHz can be ran with this command:
```
rtl_sdr -f 145000000 -s 3200000 - | ./build/spectrumserver --config config.toml
```

The example config.toml is:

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
sps=2400000 # RTL-SDR sample rate
fft_size=131072 # FFT bins
fft_threads=4 # FFT threads (set to the number of cpus you have)
frequency=145000000 # Baseband frequency
signal="iq" # real or iq
accelerator="none" # Accelerator: none, cuda, opencl
audio_sps=48000 # Audio Sample Rate
audio_compression="flac"
waterfall_size=2048
waterfall_compression="zstd"


[input.driver]
name="stdin" # Driver name
format="u8" # RTL-SDR tool outputs unsigned 8 bit IQ format

[input.defaults]
frequency=145500000 # Default frequency to show user
modulation="FM" # Default modulation
```