## windows 下使用ESPLink说明
1. 使用tools目录下的esp32-openocd 版本，乐鑫目前官方发布的版本有点问题。
2. 参考命令
`.\bin\openocd.exe -f share\openocd\scripts\interface\esp_usb_bridge.cfg -f share\openocd\scripts\target\esp32s3.cfg`

![image](https://user-images.githubusercontent.com/1648489/173272295-a6cf82e2-00b0-48b9-a6a6-4130fe895aad.png)

## Linux 下使用ESPLink说明
参考此教程  
https://github.com/wuxx/nanoESP32-C3/blob/master/README_cn.md#jtag-debug
