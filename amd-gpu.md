# AMD GPU

## AMDGPU

```bash
low level gpu overclock/underclock

echo "manual" > /sys/class/drm/card0/device/power_dpm_force_performance_level

echo "s 0 300 750"  > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 1 588 750"  > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 2 952 800"  > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 3 1041 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 4 1106 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 5 1168 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 6 1209 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "s 7 1270 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "c"            > /sys/class/drm/card0/device/pp_od_clk_voltage

echo "m 0 300 750"  > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "m 1 1000 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "m 2 1000 800" > /sys/class/drm/card0/device/pp_od_clk_voltage
echo "c"            > /sys/class/drm/card0/device/pp_od_clk_voltage

echo "r"            > /sys/class/drm/card0/device/pp_od_clk_voltage

OD_SCLK:
0:        300MHz        750mV
1:        588MHz        765mV
2:        952MHz        912mV
3:       1041MHz        981mV
4:       1106MHz       1037mV
5:       1168MHz       1106mV
6:       1209MHz       1150mV
7:       1270MHz       1150mV
OD_MCLK:
0:        300MHz        750mV
1:       1000MHz        800mV
2:       1750MHz        900mV
OD_RANGE:
SCLK:     300MHz       2000MHz
MCLK:     300MHz       2250MHz
VDDC:     750mV        1150mV
```
---

## ROCm

```
# see detailed memory information
# radeontop uses a different method and can't accurately read all workloads
rocm-smi --showmeminfo vram
```