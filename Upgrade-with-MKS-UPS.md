# Board connect
- This method is suitable connect for MKS UPS12V and UPS24V
- Wiring diagram

# Firmware setting
- Enable #define POWER_LOSS_RECOVERY in configuration_adv.h
- Enable #define BACKUP_POWER_SUPPLY       // Backup power / UPS to move the steppers on power loss
- Setting #define POWER_LOSS_ZRAISE 2      // (mm) Z axis raise on resume (on power loss with UPS)
- Setting #define POWER_LOSS_STATE HIGH    // State of pin indicating power loss, trigger level
