- [Connecting to an Android device over SSH](https://gist.github.com/raveenb/ab3217798c827be889b83b584d70b08b)

https://apkpure.com/termux/com.termux/

```bash
pkg install root-repo
pkg upgrade
pkg install openssh
passwd
sshd
ip a
pkg search <name>
pkg install <name>
```

# Utils

- how to flash the latest android (take Xiaomi Mi 8 as an example)
  - https://wiki.lineageos.org/devices/dipper/
  - https://wiki.lineageos.org/devices/dipper/install
  - `fastboot devices` && `adb sideload lineage-20.0-20230824-nightly-dipper-signed.zip`
  - https://wiki.lineageos.org/adb_fastboot_guide
  - https://download.lineageos.org/devices/dipper/builds
- [how to get root permission](https://github.com/topjohnwu/Magisk/releases)
  - [小米手机安装 Magisk 获取 Root 权限指南](https://www.bilibili.com/read/cv22771058/)
- [how to use sudo in termux](https://gist.github.com/SleepTheGod/42db91caca5ef88f18f2149eeef5e29b)
  * first `git clone` and then `pkg install tsu`
- [how to manage CPU and GPU performance and schedule](https://github.com/SmartPack/SmartPack-Kernel-Manager/releases)
- [Caffeine - Keep Screen On](https://apkcombo.com/caffeine-keep-screen-on/moe.zhs.caffeine/)