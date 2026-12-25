# Pixel 7 Pro (cheetah) kernel 6.18.69, test branch

**Test build, Pixel 7 Pro only.** Pixel 7 (panther) is not supported on this branch yet. For releases use `seventeen-6.12-battery`.

- Version: `6.18.69-android17-5-penguin-B`
- Source: https://github.com/raj-tirtha/android_kernel_google_gs201/tree/6.18-test
- Port by rchris494: https://xdaforums.com/t/pixel-7-pro-cheetah-stock-android-17-on-linux-6-18.4804576/
- On top: modem PCIe crash fix, QoS idle wakeup fix (Sultan Alsawaf), uclamp leak fix (Kevin Trejo), Wi-Fi RTS in suspend, lower CPU speed margin (about 7%)

`boot.img` is repacked without the kernel build's own AVB footer, so the ROM build adds the ROM's security patch date.
`kernel-headers` is carried over from the 6.12 branch.
The pantah tree must not list `focal_touch.ko` in `recovery/modules.load.vendor_kernel_boot`, because this kernel does not have it.
