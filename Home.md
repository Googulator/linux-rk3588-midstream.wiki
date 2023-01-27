Welcome to the linux-rk3588-midstream wiki!

Working:
- Serial console
- LED heartbeat
- PCIe 3.0 (NVMe)
- PCIe 2.0 (Wi-Fi)
- SPI flash
- Type-C / PD negotiation
- USB 2.0 and 3.0 Type-A ports
- Boot to userspace (from NVMe)
- Ethernet (make sure you enable it in kconfig)

Not working:
- USB or DP over Type-C port
- HDMI out
- HDMI in
- MicroSD
- cpufreq

Not tested:
- Everything else