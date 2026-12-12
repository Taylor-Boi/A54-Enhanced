# A54 Enhanced v2.39

## New
- Experimental 4K 60 fps recording and playback (toggle in Action)
- Optional 30 media volume steps
- Optional 24-bit speaker audio (experimental)
- Fewer debug logs (Bluetooth snoop, atrace), applied at install
- App compaction disabled and background drain auto-restrict enabled at install and every boot
- Camera services restart option in Action; they also restart on boot after a camera lib change
- Camera: digital zoom up to 25x, Camera-Patcher base
- New camera-feature.xml
- Live Blur and Vulkan toggles in Action
- Vulkan toggle also sets `vendor.debug.c2.sbwc.enable`
- `dalvik.vm.dex2oat64.enabled=true`
- Update notifications through KernelSU

## Changes
- Launcher animation type `HighEnd`
- GPU driver removed (unstable)
- Looser firmware check
