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