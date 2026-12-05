# Pixel 7 / 7 Pro (pantah) kernel 6.12.93

- Kernel by Syd (sidharthify): prebuilt 6.12.93-android16-6-syd from yaap/device_google_pantah-kernel (seventeen)
- google_bcl.ko rebuilt from sidharthify/android_kernel_google_gs201 (6.12-test, 0224ca015) with patches/bcl-no-gpu-clkdiv.patch
- Fix: BCL no longer clock-divides the GPU on vdroop, avoiding Mali DATA_INVALID_FAULT freezes on worn batteries
