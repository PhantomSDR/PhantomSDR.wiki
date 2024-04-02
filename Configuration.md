Example configurations are on the right sidebar.


# Config description

## Server
```
[server]
port=9002 # Server port
html_root="html-svelte/dist/" # HTML files to be hosted
otherusers=1 # Send where other users are listening, 0 to disable
threads=8
```
### port
This will be the network port your server wants to be hosted on
### html_root
The directory where html pages will be served
### otherusers
Show where other users are at.
### threads
Number of threads used for the webpage and demodulation

## Registration information
```
[register] # Register with the server
enable=true # Set to true to publish the server
name="Name"
antenna="Antenna"
hardware="SomeSDR"
description="Description"
url="" # Custom URL, if not server assigns http://ip:port
password="" # Secret ID/password to register, ensures only you can update the details, if left blank a random ID is generated
```
### enable
Whether to register the server with phantomsdr.github.io/servers
### name
Name of your server
### antenna
Antenna used (optional)
### hardware
SDR hardware used (optional)
### description
Additional description you would like to put (optional)
### url
Optional. Overrides the default url the server list gives. Remember to put https:// or http:// 

If empty, the server list will show as http://originating_ip:port/

## Limits
```
[limits]
audio=1000
waterfall=1000
events=1000
```
### audio
Maximum number of users who can hear audio
### waterfall
Maximum number of users who can see the waterfall
### events
Maximum number of users who can see what other users are hearing

## Input
```
[input]
sps=20000000 # Input Sample Rate
fft_size=1048576 # FFT bins
brightness_offset=0 # Waterfall brightness offset. Reduce to negative if you see black regions in the waterfall
frequency=98000000 # Baseband frequency
signal="iq" # real or iq
accelerator="none" # Accelerator: none, cuda, opencl
audio_sps=192000 # Audio Sample Rate
audio_compression="flac" # flac
waterfall_size=2048
waterfall_compression="zstd" # zstd
```
### sps
Samples per second, sample rate.
### fft_size
Size of the FFT used. This affects how far you can zoom into the waterfall. Recommended to be a power of 2 to be perfomant
### brightness_offset
Reduce to negative if you see black regions in the waterfall. Try values from -1 to -10.
### frequency
Base frequency of the input sample stream. For real signals, it is the lowest signal. For IQ signal it is the center.
### signal
Real or IQ input
### accelerator
Whether to offload the computation to the GPU or not
### audio_sps
Maximum audio samplerate, affects passband size
### audio_compression
Compression codec used to send audio over. Currently only supports flac
### waterfall_size
Target number of pixels for the waterfall width.
### waterfall_compression
Compression codec used to send the waterfall over. Currently only supports zstd

## Input
```
[input.driver]
name="stdin" # Driver name
format="u8" # Sample format: u8, s8, u16, s16, u32, s32, f32, f64
```
### name
Currently only supports streaming the input samples via stdin
### format
Format of the sample. u = unsigned, s = signed, f = float

## Default setting
This will be set when the user visits the page
```
[input.defaults]
frequency=93300000 # Default frequency to show user
modulation="WBFM" # Default modulation
```
### frequency
Default frequency
### modulation
Default modulation