\# VSCode

.vscode/

\*.code-workspace



\# Arduino / ESP8266 build artefacts

build/

\*.o

\*.a

\*.d

\*.elf

\*.bin

\*.hex

\*.map

\*.pio/

\*.log



\# PlatformIO

.pioenvs/

libdeps/



\# SPIFFS / LittleFS images

\*.spiffs

\*.lfs



\# 跨平台临时文件

.DS\_Store

Thumbs.db



\# WiFi 密钥等敏感配置

/ssid.json



\# 其他

\*.zip



\# ESP8266 四足机器人



本仓库保存了一个基于 ESP8266 的四足机器人演示项目。



\## 特性



\- 4 个舵机控制前进、后退、转弯、坐下、挥手等动作  

\- OLED 屏幕显示表情、天气、时间、电量等  

\- 按键 / 串口 / Web 界面三种控制方式  

\- WiFi 热点 + 异步 HTTP 服务器  

\- 心知天气 API 和 NTP 时间同步  

\- 电池电压 ADC 采样并映射百分比



\## 文件结构



\- `src/main.cpp` – 主程序  

\- `image.cpp` – 图片数据  

\- `platformio.ini` 或者使用 Arduino IDE  



\## 本地编译



1\. 使用 Arduino IDE：打开 `src/main.cpp`，选择 \*\*ESP8266\*\* 开发板并上传。

2\. 使用 PlatformIO：  

&nbsp;  ```bash

&nbsp;  pio run -e esp12e -t upload

# ESP8266_Robot
# ESP8266_Robot
# ESP8266_Robot
