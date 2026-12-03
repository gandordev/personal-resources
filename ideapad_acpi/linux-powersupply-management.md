# BATTERY

## Read
```bash
cat /sys/class/power_supply/BAT0/status       # Charging, Discharging, Full, Not charging
cat /sys/class/power_supply/BAT0/capacity     # porcentaje
cat /sys/class/power_supply/AC*/online        # 1 = connected charger
```

## Limit charging capacity
```bash
cat /sys/bus/platform/drivers/ideapad_acpi/VPC2004:00/conservation_mode
```
- `1`: active limit.
- `0`: charge up to 100 %.

How to change:
```bash
echo 0 | sudo tee /sys/bus/platform/drivers/ideapad_acpi/VPC2004:00/conservation_mode   # limit
echo 1 | sudo tee /sys/bus/platform/drivers/ideapad_acpi/VPC2004:00/conservation_mode   # no limit
```
