# Charm OS

Software updates for Daniel's Charm (Waveshare ESP32-S3 1.75" AMOLED).

The charm checks `update/version.txt` over Wi-Fi and, if it's newer, downloads `update/charm_os.bin`
into its spare slot and restarts. If the new version fails to start, it goes back to the old one.
