# linux

- [Images 23.08.18-rpardini-426](https://github.com/rpardini/armbian-release/releases/tag/23.08.18-rpardini-426)

## utils

- [Max out the Edge2 performance (Optional)](https://forum.khadas.com/t/guide-best-option-for-armbian-afterburner-image-by-monkablyat/19261)

```bash
alias performance="echo performance | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor /sys/class/devfreq/dmc/governor /sys/class/devfreq/fb000000.gpu/governor"
alias ondemand="echo ondemand | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor && echo dmc_ondemand | sudo tee /sys/class/devfreq/dmc/governor && echo simple_ondemand | sudo tee /sys/class/devfreq/fb000000.gpu/governor"
alias powersave="echo powersave | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor /sys/class/devfreq/dmc/governor /sys/class/devfreq/fb000000.gpu/governor"
```

- [Edge2 Cooling Fan](https://docs.khadas.com/products/sbc/edge2/add-ons/cooling-fan)

```bash
alias fanon="echo 30 | sudo tee /sys/class/fan/trigger_temp_low && echo 40 | sudo tee /sys/class/fan/trigger_temp_mid && echo 50 | sudo tee /sys/class/fan/trigger_temp_high"
```

## GPU

```bash
$ sudo dmesg | grep gpu     
[   25.487203] vdd_gpu_s0: supplied by vcc5v0_sys
[   25.489628] vdd_gpu_s0: 550 <--> 950 mV at 750 mV, enabled
[   26.996846] rockchip-pm-domain fd8d8000.power-management:power-controller: Looking up gpu-supply from device tree
[   26.996943] rockchip-pm-domain fd8d8000.power-management:power-controller: Looking up gpu-supply property in node /power-management@fd8d8000/power-controller failed
[   26.997150] mali fb000000.gpu: Kernel DDK version g18p0-01eac0
[   27.009473] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.009733] mali fb000000.gpu: Looking up mem-supply from device tree
[   27.009945] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.009988] vdd_gpu_s0: could not add device link fb000000.gpu: -EEXIST
[   27.009995] vdd_gpu_s0: Failed to create debugfs directory
[   27.010004] mali fb000000.gpu: Looking up mem-supply from device tree
[   27.010029] vdd_gpu_s0: could not add device link fb000000.gpu: -EEXIST
[   27.010035] vdd_gpu_s0: Failed to create debugfs directory
[   27.010625] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.023136] vdd_gpu_s0: could not add device link fb000000.gpu: -EEXIST
[   27.023146] vdd_gpu_s0: Failed to create debugfs directory
[   27.027307] mali fb000000.gpu: bin=0
[   27.035119] mali fb000000.gpu: leakage=15
[   27.036870] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.040626] debugfs: Directory 'fb000000.gpu-mali' with parent 'vdd_gpu_s0' already present!
[   27.057876] mali fb000000.gpu: pvtm=827
[   27.069517] mali fb000000.gpu: pvtm-volt-sel=1
[   27.077197] mali fb000000.gpu: avs=0
[   27.088582] W : [File] : drivers/gpu/arm/bifrost/platform/rk/mali_kbase_config_rk.c; [Line] : 143; [Func] : kbase_platform_rk_init(); power-off-delay-ms not available.
[   27.101196] mali fb000000.gpu: r0p0 status 5 not found in HW issues table;
[   27.101202] mali fb000000.gpu: falling back to closest match: r0p0 status 0
[   27.101206] mali fb000000.gpu: Execution proceeding normally with fallback match
[   27.101212] mali fb000000.gpu: GPU identified as 0x7 arch 10.8.6 r0p0 status 0
[   27.101271] mali fb000000.gpu: No priority control manager is configured
[   27.101647] mali fb000000.gpu: No memory group manager is configured
[   27.101680] mali fb000000.gpu: Protected memory allocator not available
[   27.102614] mali fb000000.gpu: Capping CSF_FIRMWARE_TIMEOUT to CSF_FIRMWARE_PING_TIMEOUT
[   27.103186] mali fb000000.gpu: l=10000 h=85000 hyst=5000 l_limit=0 h_limit=800000000 h_table=0
[   27.106270] mali fb000000.gpu: Probed as mali0
[   27.847960] I : [File] : drivers/gpu/arm/mali400/mali/linux/mali_kernel_linux.c; [Line] : 406; [Func] : mali_module_init(); svn_rev_string_from_arm of this mali_ko is '', rk_ko_ver is '5', built at '06:00:37', on 'Aug 14 2023'.
[   49.253576] mali fb000000.gpu: Loading Mali firmware 0x1010000
[   49.257998] mali fb000000.gpu: Mali firmware git_sha: ee476db42870778306fa8d559a605a73f13e455c 
```