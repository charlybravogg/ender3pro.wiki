## UPCOMING **Marlin bugfix-2.0.x | Custom v2.O.0** | SKR Mini E3 V3
>_ Resources: https://www.youtube.com/watch?v=OOQBdTmYaKY&list=PLzMdfkw-dD_qEMXtu0B-0T_5SzV0ApC41&index=11&t=6s&ab_channel=3DPrintscape
* 1\. uncomment `#define EEPROM_INIT_NOW` 
    * 1.1\. Intitialize EEPROM (onboard memory) on first boot after a new build (firmware).
* 2\. comment out `#define MIN_SOFTWARE_ENDSTOP_Z`
    * 2.1\. By default it does not allow you to set an Z Offset below 0.
    * 2.2\. Commenting this out allows you to customize your Z Offset in the menu after boot.

---
## **Marlin bugfix-2.0.x | Custom v1.1.1**
* 1\. comment out `#define AUTO_BED_LEVELING_BILINEAR` 
    * 1.1\. Turned off Bilinear in favor for UBL.
* 2\. uncomment `#define AUTO_BED_LEVELING_UBL`
* 3\. uncomment `#define G26_MESH_VALIDATION`
    * 3.1\. G26 Test Print Utility (Highly Recommended)

---
## **Marlin bugfix-2.0.x | Custom v1.1.0**
> _Resources: https://www.reddit.com/r/Ender3Pro/comments/sqjb99/comment/hwmi8ka/?utm_source=share&utm_medium=web2x&context=3_
* 1\. uncomment `#define LCD_BED_LEVELING`
    * 1.1\. Activates Bed leveling utility
---  
## **Marlin bugfix-2.0.x | Custom v1.0.0**
> _Resources: https://youtu.be/iaQSXZsybl0_
* 1\. uncomment `#define BLTOUCH`
* 2\. uncomment `#define USE_PROBE_FOR_Z_HOMING`
* 3\. set value `#define NOZZLE_TO_PROBE_OFFSET { -44, -7, 0 }`
* 4\. uncomment `#define AUTO_BED_LEVELING_BILINEAR`
* 5\. uncomment `#define Z_SAFE_HOMING` 
* 6\. uncomment `#define PROBE_OFFSET_WIZARD` 