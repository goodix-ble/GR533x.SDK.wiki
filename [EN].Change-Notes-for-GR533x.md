## [v1.0.7](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.7)
> GR533x Official SDK v1.0.7, Released By Goodix

### 1. System 

1. Added support for GR5331DEBI in BGA45 package.
2. Added data verification for eFuse UUID and OTP1 in sys_trim_info_sync(). If verification fails, an error will be returned and the system will enter an infinite loop by default. 
3. Implemented logging of POR and full reset events. The specific reset reason can be obtained by calling 
sys_device_reset_reason(). 
4. Replaced WFI instructions with WFE to address potential loss of wake-up sources. 
5. Resolved unaligned memory access issues during Flash OTP read operations. 
6. Resolved a low-probability issue where the Bluetooth LE baseband might hang after waking up due to not 
checking the Bluetooth LE Comm Timer state before sleep. 
7. Resolved a hardfault issue that could occur in the app_bootloader project when BLE_SUPPORT in custom_config.h was set to 0. 
8. Resolved a hardfault issue that could occur due to invoking FPB PATCH during warm boot in edge cases. 
9. Resolved a hardfault issue that could occur during byte-wise memory copying with memcpy from the GCC nano 
library when the FPB module was in use. 
10. Optimized RAM retention voltage in low temperature scenarios. 
11. Optimized sys_firmware_jump() to support self-jump functionality. 
12. Optimized the RAM_CODE region configuration in the scatter-loading files for Keil, GCC, and IAR. 
13. Optimized the code size when Bluetooth LE functionality is disabled. 
14. Optimized the CRC32 algorithm for generating static Bluetooth addresses based on Chip UID, reducing code 
size by 1 KB. 
15. Updated the SDK to use the internal low-speed clock source by default. 
16. Updated hal_nvic_systemo_reset() to use full reset instead of watchdog reset. 

### 2. Peripheral 

1. Resolved a hardfault issue caused by reentrancy of the UART polling interface. 
2. Resolved an issue where, in UART DMA mode, app_uart_abort() might fail in certain edge cases. 
3. Resolved an issue where the interrupt flag was not cleared during deinitialization of the ARM Timer. 
4. Resolved an issue where, in sleep mode, starting the App Timer could cause lpcycles configuration failure 
with high probability. 
5. Optimized the execution time of the AON_WDT feeding function. 
6. Optimized interrupt protection during ADC sampling. 

### 3. Bluetooth 
 
1. Added support for Secure Connections (SC) and arbitrary combinations of public and static addresses in Find 
My. 
2. Resolved an issue of failing to update to the maximum data length by calling ble_gap_data_lengh_update() 
when coded PHY was used. 
3. Resolved an issue where the GATT Client could not distinguish between service discovery failure and 
successful service discovery completion.
4. Fixed an issue where insufficient bandwidth during simultaneous master and slave connections could result 
in active connection attempts failing with a 0xCB error and prevent advertising from being started. 
5. Resolved an issue where ble_gap_rpa_list_get() could result in illegal memory access under certain edge 
cases. 
6. Resolved an issue where rejecting a connection parameter update caused the application to report an 
abnormal event. 
7. Fixed an issue where a 30-second timeout was not triggered after the slave initiated an SMP request and did 
not receive a response. 
8. Resolved an issue where updating advertising data conflicted with other Bluetooth LE services in specific 
scenarios. 
9. Optimized the formula for calculating the Bluetooth LE activity resource count. 
10. Optimized the Mesh protocol stack and example projects. 
11. Updated the default SYSTEM_POWER_MODE to SYSLDO when BLE_RF_TX_MODE_HPA_MODE was used. 
12. Updated the data length and the maximum default transmission time in the ble_app_throughput example 
project. 
13. Updated the DTM example project to enable ramp-up by default, with an option for users to disable it if 
needed. 
14. Updated the default MTU configuration to 247. 
15. Updated the execution time parameters of the frame pushing function to prevent the theoretical risk of 
baseband lock-up.


***
## [v1.0.6](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.6)
> GR533x Official SDK v1.0.6, Released By Goodix

### 1. System

1. Resolved SRAM data retention exceptions in low temperature conditions.
2. Added an API to retrieve the system reset reason.
3. Reduced the SRAM space occupied by the interrupt vector table.
4. Improved XO stability during chip boot.
5. Optimized ESD performance.
6. Optimized pwr_mgmt_ultra_sleep implementation.
7. Improved the slow clock calibration strategy.
8. Upgraded IAR IDE (V9.40.1 and later versions required).

### 2. Peripheral

1. Resolved the exception that ITM printing did not work.
2. Optimized the inaccurate I2C timeout parameters.
3. Optimized the SPI driver.
4. Improved the ADC calibration strategy.
5. Resolved abnormal baud rates caused by CPLL.

### 3. Bluetooth

1. Resolved LCP data packet transmission exceptions.
2. Fixed the disconnection issue caused by parameter update at Bluetooth LE 2M PHY.
3. Improved Bluetooth TX advertising performance.
4. Supported LCP 1 kHz.
5. Fixed the disconnection issues of some mobile phones at Bluetooth LE 2M (TX)/1M (RX) PHY.
6. Fixed the disconnection issues in multi-connection scenarios.
7. Resolved DFU exceptions in multi-connection scenarios.
8. Resolved possible memory leak in extended advertising scenarios.
9. Optimized the MAC address de-duplication algorithm.


***


## [v1.0.5](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.5)

1. GR533x Official SDK v1.0.5, Released By Goodix

### [v1.0.5_patch_1](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.5_patch_1)


- change(s) based on v1.0.5:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   Low dcore voltage for mem margin causes memory access error   |   Bug   |   [Low dcore voltage for mem margin causes memory access error](https://github.com/goodix-ble/GR533x.SDK/issues/1)   |


### [v1.0.5_patch_2](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.5_patch_2)

- change(s) based on v1.0.5:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   Low dcore voltage for mem margin causes memory access error   |   Bug   |   [Low dcore voltage for mem margin causes memory access error](https://github.com/goodix-ble/GR533x.SDK/issues/1)   |
|   2   |   Improve failed indicator for max drift rate of boardcast packet   |   Bug   |   [Improve failed indicator for max drift rate of boardcast packet](https://github.com/goodix-ble/GR533x.SDK/issues/2)   |