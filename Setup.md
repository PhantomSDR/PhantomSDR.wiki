# Setup Instructions

## Compile and install the software
Installation link on the sidebar

For windows users, there is a precompiled binary in the releases tab.

## Edit config.toml
Configuration link on the sidebar

## Run the software
The SDR should have a software command that outputs samples to standard out. Run it:
```
sdr_rx_command | ./path/to/spectrumserver --config config.toml
```

Recommended: setup HTTPS, using nginx or apache and forward to the spectrum server.