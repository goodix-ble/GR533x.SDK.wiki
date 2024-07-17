## [v1.0.6](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.6)
> GR533x Official SDK v1.0.6, Released By Goodix

- 系统相关

1) 解决低温条件下SRAM Retention数据异常问题。
2) 增加获取系统复位原因的接口。
3) 优化中断向量表的SRAM占用。
4) 改善芯片启动时的XO稳定性。
5) 提升ESD性能。
6) 重新优化 pwr_mgmt_ultra_sleep 的实现方式。
7) 改进慢速时钟校准策略。
8) 升级IAR IDE环境，IAR开发版本不低于9.40.1。

- 外设相关

1) 修复ITM功能打印无效问题。
2) 解决I2C超时参数不准确的问题。
3) 优化SPI驱动。
4) 改进ADC校准方案。
5) 解决由CPLL导致的串口波特率异常问题。

- 蓝牙相关

1) 解决LCP数据包发送异常问题。
2) 修复蓝牙2M Phy 进行参数更新时的断链问题。
3) 改善蓝牙Tx广播指标。
4) 增加对LCP 1KHz的支持。
5) 解决蓝牙PHY在Tx 2M、Rx 1M配置下部分手机容易断连的问题。
6) 优化多连接环境下的断连问题。
7) 解决多连接环境下DFU升级异常问题。
8) 修复扩展广播下可能导致的内存泄露。
9) 优化MAC地址去重算法。


***


## [v1.0.5](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.5)

1. GR533x Official SDK v1.0.5, Released By Goodix

### [v1.0.5_patch_1](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.5_patch_1)


- change(s) based on v1.0.5:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   解决mem margin电压配置过低导致的内存访问错误   |   Bug   |   [Low dcore voltage for mem margin causes memory access error](https://github.com/goodix-ble/GR533x.SDK/issues/1)   |


### [v1.0.5_patch_2](https://github.com/goodix-ble/GR533x.SDK/releases/tag/v1.0.5_patch_2)

- change(s) based on v1.0.5:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   解决mem margin电压配置过低导致的内存访问错误   |   Bug   |   [Low dcore voltage for mem margin causes memory access error](https://github.com/goodix-ble/GR533x.SDK/issues/1)   |
|   2   |   优化广播包的一些指标，改善RF性能   |   Bug   |   [Improve failed indicator for max drift rate of boardcast packet](https://github.com/goodix-ble/GR533x.SDK/issues/2)   |