We recommend updating to this schema. However, if your assets are still using the old parameter scheme, you can switch to them by adding the `--use-old-reporter` launch argument. Be aware that this will be deprecated in the future and an official announcement will be made for its sunset.

## Migration from Old Parameter Schema

Need to migrate your existing prefabs? You can convert your existing parameters to the new standard using this chart.

| Old Parameter | New Parameter |
| ------------- | ----------------- |
| osc_focus_left | BFI/NeuroFB/FocusLeft |
| osc_focus_right | BFI/NeuroFB/FocusRight |
| osc_focus_avg | BFI/NeuroFB/FocusAvg |
| osc_relax_left | BFI/NeuroFB/RelaxLeft |
| osc_relax_right | BFI/NeuroFB/RelaxRight |
| osc_relax_avg | BFI/NeuroFB/RelaxAvg |
| osc_heart_bpm | BFI/Biometrics/HeartBeatsPerMinute |
| osc_heart_bps | BFI/Biometrics/HeartBeatsPerSecond |
| osc_oxygen_percent | BFI/Biometrics/OxygenPercent |
| osc_respiration_bpm | BFI/Biometrics/BreathsPerMinute |
| osc_band_power_left_alpha | BFI/PwrBands/Left/Alpha |
| osc_band_power_left_beta | BFI/PwrBands/Left/Beta |
| osc_band_power_left_theta | BFI/PwrBands/Left/Theta |
| osc_band_power_left_delta | BFI/PwrBands/Left/Delta |
| osc_band_power_left_gamma | BFI/PwrBands/Left/Gamma |
| osc_band_power_right_alpha | BFI/PwrBands/Right/Alpha |
| osc_band_power_right_beta | BFI/PwrBands/Right/Beta |
| osc_band_power_right_theta | BFI/PwrBands/Right/Theta |
| osc_band_power_right_delta | BFI/PwrBands/Right/Delta |
| osc_band_power_right_gamma | BFI/PwrBands/Right/Gamma |
| osc_band_power_avg_alpha | BFI/PwrBands/Avg/Alpha |
| osc_band_power_avg_beta | BFI/PwrBands/Avg/Beta |
| osc_band_power_avg_theta | BFI/PwrBands/Avg/Theta |
| osc_band_power_avg_delta | BFI/PwrBands/Avg/Delta |
| osc_band_power_avg_gamma | BFI/PwrBands/Avg/Gamma |
| osc_battery_lvl | BFI/Info/BatteryLevel |
| osc_is_connected | BFI/Info/DeviceConnected |
| osc_time_diff | BFI/Info/SecondsSinceLastUpdate |
| HueShift | BFI/Addons/HueShift |
