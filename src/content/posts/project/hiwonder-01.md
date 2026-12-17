---
title: Hiwonder 六足机器人
published: 2026-12-17
updated: 2026-12-17
description: 幻尔六足机器人编队控制开发
image: /assets/bolg_cover/hiwonder-01.webp
tags: [六足机器人, Zigbee, 群控]
category: 项目
draft: false
author: larry
password: ""
passwordHint: ""
---

---

# 前言

>本文档记录幻尔六足机器人（2027 年前版本）的群体控制实现方式。方案采用 ZigBee 通信，通过 `jethexa_sdk` 软件包调用预编写的动作文件，并经由串口（ZigBee 模块）下发指令，完成集群统一控制。

- **基础环境**
  
  | **主机设备**   | JetSon Nano B01                                              |
  | -------------- | ------------------------------------------------------------ |
  | **操作系统**   | Ubuntu 18.04 LTS                                             |
  | **传感器设备** | ZigBee                                                       |
  | **ROS版本**    |                                                              |
  | **补充说明**   | 本环境为项目/测试的基础运行环境，后续所有操作均基于此环境开展，若环境有变更，需在文档中同步更新。 |
- **参考链接**
  | https://hiwonder.com.cn/course.html |
  | ----------------------------------- |

本文件将在上述基础环境的框架下，详细记录项目开发、测试验证等相关工作的进展。各具体模块可根据实际需求灵活规划与补充。鉴于篇幅及内容聚焦考量，有关系统安装及部分常用配置的具体细节将不做赘述。

项目地址（private）：https://github.com/plx00/ZigbeeControl.git

# 1. jethexa_sdk

这个项目中也有，但是原本位置位于他的源码项目目录，地址为：/home/hiwonder/jethexa（源码）/src/jethexa_sdk/src/jethexa_sdk，使用的时候复制到了项目目录下了。

| 文件                      | 作用                                                         |
| ------------------------- | ------------------------------------------------------------ |
| `__init__.py`             | SDK 包入口，统一导出模块、初始化配置或公共接口。             |
| `action_group_control.py` | 动作组控制，负责加载、解析、执行和停止动作文件。             |
| `serial_servo.py`         | 串口舵机控制核心，负责舵机指令封装、串口通信、角度 / 位置控制。 |
| `serial_servo_io.py`      | 串口舵机底层 I/O，负责串口打开、收发、协议帧处理等。         |
| `pwm_servo.py`            | PWM 舵机控制，用于支持 PWM 接口的舵机或相关执行机构。        |
| `pid.py`                  | PID 控制算法，用于姿态、速度或位置闭环调节。                 |
| `pid.pyc`                 | `pid.py` 编译后的字节码缓存，Python 运行时自动生成。         |
| `fusion.py`               | 传感器数据融合，如 IMU、姿态角、加速度等数据处理。           |
| `deltat.py`               | 时间差 / 周期计算，常用于控制循环、步态周期和动作时间管理。  |
| `colors.py`               | 颜色识别、颜色阈值或颜色参数配置。                           |
| `buzzer.py`               | 蜂鸣器控制，用于提示音、报警音或状态反馈。                   |
| `misc.py`                 | 通用工具函数，如数据转换、校验、日志、延时等。               |
| `__pycache__/`            | Python 模块编译缓存目录，可删除，运行后会重新生成。          |

ZigBee 群控链路主要会用到：

- `action_group_control.py`：加载并调用动作文件；
- `serial_servo.py` / `serial_servo_io.py`：通过串口发送舵机指令；
- ZigBee 模块作为串口通信链路，接收上位机或主控下发的控制命令。



# 2. 动作编辑

这个可以直接参考他的官方教程，分三个部分。

- 第1课+上位机功能说明.pdf
- 第2课+动作编辑教学.pdf
- 第3课+动作导出与导入.pdf

对应的备份链接：https://1831996731.share.123pan.cn/123pan/wdzVjv-g4mmd

后续新增动作时，需将对应的动作文件放置到项目的 `RunActionSets` 目录中，并在代码中完成相应的调用配置。

# 3. oled 显示

机器人屏幕显示内容需要加 **E-STEAM**，需修改原文件`oled_display.py`，文件地址：/home/hiwonder/jethexa（源码）/src/jethexa_peripherals/scripts。

```python
#!/usr/bin/env python3

# 此文件为 JetHexa 的一部分(this file is part of JetHexa)
# oled_display.py 实现oled屏幕显示系统状态, 传感器参数等(oled_display.py implements the display of system status, sensor parameters, etc. on the OLED screen)

import sys
import os
import signal
import subprocess

import threading
from cv2 import invert
import rospy
import rospkg
import std_msgs.msg
import std_srvs.srv
import numpy as np
import queue
import psutil

from PIL import Image, ImageDraw, ImageFont

import time
import Adafruit_SSD1306
from vision_utils import fps
from wireless_utils import dev_state
from std_srvs.srv import SetBool, SetBoolRequest, SetBoolResponse
from std_msgs.msg import Float32
import Jetson.GPIO as GPIO
from button_helper import ButtonHelper


class Cutscens:
    def __init__(self, direction, increment, new_gram_name):
        self.direction = direction
        self.increment = increment
        self.new_gram_name = new_gram_name
        self.now_gram = None
        self.pixel_index = 0
    

class OledDisplayNode:
    def __init__(self, name, anonymous=True, log_level=rospy.INFO):
        # 按钮初始化, 按钮切换画面(initialize the button and use it to switch the image)
        GPIO.setmode(GPIO.BCM)
        GPIO.setup(4, GPIO.IN)
        self.btn = ButtonHelper(read_button=lambda : GPIO.input(4), clicked_cb=self.clicked_callback)

        rospy.init_node(name, log_level=log_level)
        self.node_name = name
        self.voltage = 0.0
        self.voltage_sub = rospy.Subscriber('/voltage', Float32, self.voltage_update, queue_size=1)

        # 初始化OLED和相关的资源(initialize OLED and related resources)
        self.screen = Adafruit_SSD1306.SSD1306_128_32(rst=None, i2c_bus=1, gpio=1, i2c_address=0x3C)
        self.screen.begin() # 启动屏幕(enable the screen)
        self.fps = fps.FPS() # 屏幕 fps 统计器(fps counter of the screen)

        # 实现功能用到的变量资源(the variable resources for function implementation)
        self.lock = threading.RLock()
        self.on_off = True # 是否打开屏幕显示(whether to open the screen display)
        self.refresh_enable = True # 是否定时刷新屏幕(whether to refresh the screen at regular intervals)

        self.last_gram = None # 最后一次输出到到屏幕上的数据(the last data outputted to the screen)
        self.current_gram_name = "clear" # 当前显示的缓存的名称(the name of the currently displayed cache)
        self.current_cutscenes = None # 当前正在执行的过场动画(the transition animation currently being executed)
        self.cutscenes = queue.Queue(maxsize=1) # 过场动画队列(transition animation queue)
        self.font = ImageFont.load_default() # 加载字体(load font)

        # 定时反相显示,防止烧屏用(timed inverse display to prevent the screen from burning)
        self.invert = False # 是否反相显示(whether to display in inverse)
        self.invert_interval = 30 # 定时反相的实际间隔(the actual interval for timed inverse display)
        self.invert_timestamp = time.time() # 上次反相的时间戳(the timestamp of the last inverse display)

        # 建立各个画面的缓存(establish caches for each image)
        self.grams = {"clear": np.zeros((32, 128), dtype=np.uint8), # 纯黑画面(pure black image)
                      "full": np.full((32, 128), 255, dtype=np.uint8)} # 纯白画面(pure white image)


        # self.load_logo() # 加载logo(load logo)
        self.load_logo_ttf()

        self.sys_states_update(0) 
        self.wifi_iface = rospy.get_param('~wifi_iface', 'wlan0') # 获取要显示无线网卡的设备名称(get the device name of the wireless network card to be displayed)
        self.wireless_states_update(0)

        # 添加显示logo的过场, 让logo从下到上飞入oled(Add a transition to display the logo, and make the logo fly in from the bottom to the top of the OLED screen)
        self.cutscenes.put(Cutscens('bt', 1, 'logo')) 
        # 添加定时器, 3.5秒后让系统状态信息飞入oled(Add a timer, and make the system status information fly in to the OLED screen 3.5 seconds later)
        rospy.Timer(rospy.Duration(3.5), lambda _: self.cutscenes.put(Cutscens('bt', 4, 'sys')), oneshot=True)

        # 开始扫描按钮状态(start to scan the button status)
        rospy.Timer(rospy.Duration(0.05), lambda _:self.btn.update_button())

        # 控制显示的各种service、topic(control the display of various services and topics)
        self.set_refresh_enable_srv = rospy.Service("set_refresh_enable", SetBool, self.set_refresh_enable_srv_callback)
        self.set_on_off_srv = rospy.Service("on_off", SetBool, self.set_on_off_srv_callback)
        self.timestamp = time.time()
        rospy.on_shutdown(self.display_off)

        # 让系统状态和wifi状态定时刷新(refresh the system and wi-fi status at regular intervals)
        rospy.Timer(rospy.Duration(1), self.sys_states_update)
        rospy.Timer(rospy.Duration(2), self.wireless_states_update)
        # 开始定时刷新屏幕(start refreshing the screen at regular intervals)
        rospy.Timer(rospy.Duration(0.06666), self.refresh)


    def clicked_callback(self, _):
        if self.timestamp > time.time():
            return
        self.timestamp = time.time() + 0.5
        if self.current_gram_name == 'sys':
            self.cutscenes.put_nowait(Cutscens('bt', 5, 'wireless'))
        if self.current_gram_name == 'wireless':
            self.cutscenes.put_nowait(Cutscens('bt', 5, 'sys'))

    def voltage_update(self, msg: Float32):
        self.voltage = msg.data

    def set_on_off_srv_callback(self, msg:SetBoolRequest):
        """
        设置是否开启显示(set whether to enable the display)
        """
        with self.lock:
            self.on_off = msg.data
            if not self.on_off: # 设置为关闭, 即不显示, 显示纯黑色画面(set to be turned off, i.e. not to display, and display a pure black screen)
                self.screen.image(Image.fromarray(self.grams['clear']).convert('1'))
                self.screen.display()
            else:
                # 开启显示, 将最后显示的画面重新输出到屏幕(turn on display and output the last displayed image to the screen again)
                try:
                    self.screen.image(Image.fromarray(self.last_gram).convert('1'))
                    self.screen.display()
                    self.last_gram = None
                except Exception as e:
                    rospy.logerr(str(e))
        return SetBoolResponse(success=True)
    
    def display_off(self):
        self.screen.image(Image.fromarray(self.grams['clear']).convert('1'))
        self.screen.display()

    def set_refresh_enable_srv_callback(self, msg: SetBoolRequest):
        """
        设置是否刷新屏幕(set whether to refresh the screen)
        有时候会禁用刷新,例如自平衡时刷新屏幕可能会导致读取i延mu时使自平衡卡顿(Sometimes refreshing is disabled, for example, when self-balancing, refreshing the screen may cause delay in reading IMU and make the balance unstable)
        """
        self.refresh_enable = msg.data
        return SetBoolResponse(success=True)
        
    def load_logo(self):
        """
        加载logo图片并且转换成可以在oled上显示的缓存数据(load the logo image and convert it to cache data that can be displayed on the OLED)
        """
        logo = rospy.get_param('~logo', os.path.join(rospkg.RosPack().get_path('jethexa_peripherals'), 'resources/hiwonder_logo.png'))
        gray_logo = Image.open(logo).resize((120, 14)).convert('L')
        logo_gram = np.array(gray_logo, dtype=np.uint8) // 128 * 255
        bg_gram = np.zeros((32, 128), dtype=np.uint8)
        bg_gram[9:9 + logo_gram.shape[0], 4: 4 + logo_gram.shape[1]] = logo_gram
        self.grams['logo'] = bg_gram

    def load_logo_ttf(self):
        """
        显示大字体文字 E-STEAM，适配 OLED 蓝色显示
        """
        from PIL import ImageFont, ImageDraw

        # 创建背景图：128x32，灰度模式（L），背景为黑
        bg_img = Image.new('L', (128, 32), 0)
        draw = ImageDraw.Draw(bg_img)

        # 加载更大的字体
        try:
            font_path = "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"
            font = ImageFont.truetype(font_path, 20)  # 尺寸调大
        except:
            font = ImageFont.load_default()

        # 设置文字并居中绘制
        text = "E-STEAM"
        text_width, text_height = draw.textsize(text, font=font)
        x = (128 - text_width) // 2
        y = (32 - text_height) // 2
        draw.text((x, y), text, font=font, fill=255)  # fill=255 表示亮，OLED 上为蓝

        # 转换为 numpy 数组，供 OLED 显示
        logo_gram = np.array(bg_img, dtype=np.uint8)
        self.grams['logo'] = logo_gram
    
    def sys_states_update(self, timer_event):
        """
        更新系统状态信息并生成新的系统状态信息oled显示缓存(update the system status information and generate new OLED display cache for the system status information)
        """
        img = Image.new('1', (self.screen.width, self.screen.height))
        draw = ImageDraw.Draw(img)
        draw.rectangle((0, -1, self.screen.width, self.screen.height + 1), outline=0, fill=0)
        mem = psutil.virtual_memory()
        cpu = psutil.cpu_percent()
        disk = psutil.disk_usage('/')
        draw.rectangle((0, 0, self.screen.width - 1, 11), outline=0, fill=255)
        draw.text((27, 0),   "SYSTEM STATE", font=self.font, fill=0)
        draw.text((4, 11),   "CPU:{}%".format(cpu), font=self.font, fill=255)
        draw.text((66, 11),  "MEM:{:0.1f}%".format(mem.used/mem.total * 100.0), font=self.font, fill=255)
        draw.text((4, 21),  "DISK:{}%".format(int(disk.percent)), font=self.font, fill=255)
        draw.text((66, 21), "BAT:{:.2f}v".format(self.voltage), font=self.font, fill=255)
        self.grams['sys'] = np.array(img, dtype=np.uint8) * 255


    def wireless_states_update(self, timer_event):
        """
        更新WIFI状态信息并生成新的WIFI状态信息oled显示缓存(update the WIFI status information and generate new OLED display cache for the WIFI status information)
        """
        img = Image.new('1', (self.screen.width, self.screen.height))
        draw = ImageDraw.Draw(img)
        draw.rectangle((0, -1, self.screen.width, self.screen.height + 1), outline=0, fill=0)
        draw.rectangle((0, 0, self.screen.width - 1, 11), outline=0, fill=255)
        wlan_ip = psutil.net_if_addrs()[self.wifi_iface][0].address
        wlan_state = dev_state('wlan0')
        draw.text((40, 0),   "WIRELESS", font=self.font, fill=0)
        draw.text((4, 11),   wlan_state['mode'] + ' SSID:' + wlan_state['ssid'], font=self.font, fill=255)
        draw.text((4, 21),   "IP:" + wlan_ip, font=self.font, fill=255)
        self.grams['wireless'] = np.array(img, dtype=np.uint8) * 255


    def imu_state_update(self, msg):
        """
        更新IMU状态信息并生成新的IMU状态信息oled显示缓存(update the IMU status information and generate new OLED display cache for the IMU status information)
        这个是被IMU相关包发布的topic触发的(this is triggered by the topic published by the IMU related package)
        """
        img = Image.new('1', (self.screen.width, self.screen.height))
        draw.rectangle((0, -1, self.screen.width, self.screen.height + 1), outline=0, fill=0)
        draw = ImageDraw.Draw(img)
        draw.rectangle((0, 0, self.screen.width - 1, 11), outline=0, fill=255)
        draw.text((50, 0),   "IMU RAW", font=self.font, fill=0)
        draw.text((4, 11), 'AX:{:1.1f} AY:{:1.1f} AZ:{:1.1f}'.format(0.0, 0.0, 0.0), font=self.font, fill=255)
        draw.text((4, 21), 'GX:{:1.1f} GY:{:1.1f} GZ:{:1.1f}'.format(0.0, 0.0, 0.0), font=self.font, fill=255)
        self.grams['imu_raw'] = np.array(img, dtype=np.uint8) * 255

        img = Image.new('1', (self.screen.width, self.screen.height))
        draw = ImageDraw.Draw(img)
        draw.rectangle((0, 0, self.screen.width - 1, 11), outline=0, fill=255)
        draw.text((38, 0),   "IMU EULER", font=self.font, fill=0)
        draw.text((4, 11), 'EX:{:.2f}'.format(0.0), font=self.font, fill=255)
        draw.text((64, 11), 'EX:{:.2f}'.format(0.0), font=self.font, fill=255)
        draw.text((4, 21), 'EZ:{:.2f} '.format(0.0), font=self.font, fill=255)
        self.grams['imu_euler'] = np.array(img, dtype=np.uint8) * 255

        draw.rectangle((0, 0, self.screen.width - 1, 11), outline=0, fill=255)
        draw.text((20, 0),   "IMU QUARTERNION", font=self.font, fill=0)
        draw.text((4, 11), 'EX:{:.2f}'.format(0.0), font=self.font, fill=255)
        draw.text((64, 11), 'EY:{:.2f}'.format(0.0), font=self.font, fill=255)
        draw.text((4, 21), 'EZ:{:.2f} '.format(0.0), font=self.font, fill=255)
        draw.text((64, 21), 'EW:{:.2f} '.format(0.0), font=self.font, fill=255)
        self.grams['imu_quart'] = np.array(img, dtype=np.uint8) * 255

    def refresh(self, timer_event):
        self.fps.update()
        # 如果未开启屏幕或者未开启刷新不需要做后面操作(If the screen is not turned on or the refresh is not enabled, there is no need to perform the subsequent operations)
        if not self.on_off or not self.refresh_enable:
            return

        final_gram = None
        if self.current_cutscenes is None: # 如果过场动画为空那么就检测一下有没有过场动画要显示(If the transition animation is empty, then check if there is any transition animation to display)
            try: 
                self.current_cutscenes = self.cutscenes.get(block=False)
            except Exception as e:
                pass
            if self.current_cutscenes is not None:
                self.current_cutscenes.now_gram = self.grams[self.current_gram_name]
                self.current_cutscenes.new_gram = self.grams[self.current_cutscenes.new_gram_name]

        if self.current_cutscenes is not None: # 有过场(there is transition)
            # 从左往右飞入(fly in from left to right)
            if self.current_cutscenes.direction == 'lr': 
                self.current_cutscenes.pixel_index += self.current_cutscenes.increment
                if self.current_cutscenes.pixel_index <= 128:
                    now = self.current_cutscenes.now_gram[:, :-self.current_cutscenes.pixel_index]
                    new = self.current_cutscenes.new_gram[:, -self.current_cutscenes.pixel_index:]
                    final_gram = np.hstack((new, now))
                else: # 超过了画面宽度, 就是已经完成了飞入(if it exceeds the width of the image, the fly-in animation has been completed)
                    self.current_gram_name = self.current_cutscenes.new_gram_name # 将新的画面名称设为当前名称(set the new image name to the current one)
                    self.current_cutscenes = None # 清除过场(clear the transition)

            # 从右往左飞入(fly in from right to left)
            elif self.current_cutscenes.direction == 'rl':
                self.current_cutscenes.pixel_index += self.current_cutscenes.increment
                if self.current_cutscenes.pixel_index <= 128:
                    now = self.current_cutscenes.now_gram[:, self.current_cutscenes.pixel_index:]
                    new = self.current_cutscenes.new_gram[:, :self.current_cutscenes.pixel_index ]
                    final_gram = np.hstack((now, new))
                else: # 超过了画面宽度, 就是已经完成了飞入(if it exceeds the width of the image, the fly-in animation has been completed)
                    self.current_gram_name = self.current_cutscenes.new_gram_name # 将新的画面名称设为当前名称(set the new image name to the current one)
                    self.current_cutscenes = None # 清除过场(clear the transition)
            # 从上往下飞入(fly in from the top to the bottom)
            elif self.current_cutscenes.direction == 'tb': 
                self.current_cutscenes.pixel_index += self.current_cutscenes.increment
                if self.current_cutscenes.pixel_index <= 32:
                    now = self.current_cutscenes.now_gram[:-self.current_cutscenes.pixel_index, :]
                    new = self.current_cutscenes.new_gram[-self.current_cutscenes.pixel_index:, :]
                    final_gram = np.vstack((new, now))
                else: # 超过了画面高度, 就是已经完成了飞入(if it exceeds the width of the image, the fly-in animation has been completed)
                    self.current_gram_name = self.current_cutscenes.new_gram_name # 将新的画面名称设为当前名称(set the new image name to the current one)
                    self.current_cutscenes = None # 清除过场(clear the transition)

            # 从下往上飞入(fly in from the bottom to the top)
            elif self.current_cutscenes.direction == 'bt':
                self.current_cutscenes.pixel_index += self.current_cutscenes.increment
                if self.current_cutscenes.pixel_index <= 32:
                    now = self.current_cutscenes.now_gram[self.current_cutscenes.pixel_index:, :]
                    new = self.current_cutscenes.new_gram[:self.current_cutscenes.pixel_index, :]
                    final_gram = np.vstack((now, new))
                else: # 超过了画面高度, 就是已经完成了飞入(if it exceeds the width of the image, the fly-in animation has been completed)
                    self.current_gram_name = self.current_cutscenes.new_gram_name # 将新的画面名称设为当前名称(set the new image name to the current one)
                    self.current_cutscenes = None # 清除过场(clear the transition)

            else: # 要求转场, 但是未指定过场动画就直接显示新的画面(If a transition is requested but no transition animation is specified, the new image will be displayed directly)
                final_gram = self.current_cutscenes.new_gram
                self.current_gram_name = self.current_cutscenes.new_gram_name
                self.current_cutscenes = None
        
        if final_gram is None: #如果上面过场动画没有处理出新的画面来(if the transition animation above has not produced a new iamge)
            """
            有要显示的gram且与上次刷新出来的不是同一个gram才将数据输出到oled屏幕(Only output the data to the OLED screen if there is a gram to display and it is different from the last refreshed one)
            注意判断的是内存地址. 若用[]索引修改,因数组在内存上的地址没有改变, 不会进行刷新(The comparison should be based on memory address. If you modify the array using [] indexing, the address of the array in memory will not change, and the screen will not be refreshed)
            必须要替换整个数组才会刷新(You must replace the entire array to refresh the screen)
            """
            if self.current_gram_name in self.grams and not self.last_gram is self.grams[self.current_gram_name]:
                final_gram = self.grams[self.current_gram_name]
            
        if final_gram is not None :
            # 每经过 x 秒将画面显示颜色反相(黑白反转), 保护oled显示屏不烧屏(Every x seconds, the image color will be inverted (black and white reversed) to protect the OLED display screen from burning)
            # invert_interval 为反相的间隔时间(invert_interval is the interval time for inversion)
            if self.invert_interval > 0 and time.time() - self.invert_timestamp > self.invert_interval:
                self.invert_timestamp = time.time()
                self.invert = not self.invert 
            r_final_gram = final_gram
            if self.invert:
                r_final_gram = (final_gram + 1) * 255 # 因数组类型为 uint8, 所以 白=255, 黑=0, 255 + 1 = 0, 0+1 = 1, 再*255 就实现黑白反相了(Because the array type is uint8, white is 255 and black is 0. Adding 1 to 255 results in 0, and adding 1 to 0 results in 1. Multiplying by 255 achieves black and white inversion)

            self.screen.image(Image.fromarray(r_final_gram).convert('1'))
            try:
                self.screen.display()
                self.last_gram = r_final_gram 
            except Exception as e:
                pass
    
def main(args=None):
    try:
        oled_display_node = OledDisplayNode('oled_display_node', log_level=rospy.INFO)
        rospy.spin()
    except Exception as e:
        rospy.logerr(str(e))


if __name__ == "__main__":
    main()
```



# 4. ZigbeeControl

基于串口的机器人动作控制程序，通过 udev 绑定 USB 串口，systemd 开机自启。



## a. 目录结构

```bash
ZigbeeControl/
├── config.py          # 唯一配置来源：机器人ID、串口参数、动作映射、路径
├── main.py            # 主程序：串口收发 + 指令处理 + 动作执行
├── toggle.py          # 按键切换 startup_zigbee.service 启停
├── init.sh            # 初始化脚本（udev 规则 + systemd 服务）
├── README.md
├── jethexa_sdk/       # 依赖包：serial_servo、buzzer 等
└── RunActionSets/     # 动作组 .d6a 文件目录
```



## b. 快速开始

### i. 修改机器人 ID

打开 `config.py`，修改：

```python
ROBOT_ID = "2"
```

> 只需改这一处，无需其他文件。ID 为单个字符（如 `1`、`2`、`A` 等）。



### ii. 确认动作组目录

确保 `RunActionSets/` 目录位于**项目根目录**下，且包含 `.d6a` 动作组文件。

`config.py` 会通过 `__file__` 自动获取项目根目录，无需手动填写绝对路径：

```python
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
ACTION_SET_PATH = os.path.join(BASE_DIR, "RunActionSets")
```



### iii. 运行初始化脚本

在项目目录下以 root 运行：

```bash
cd /home/hiwonder/ZigbeeControl   # 或你实际部署的目录
sudo bash init.sh
```

脚本会执行：

- 检查 `main.py`、`config.py`、`toggle.py` 是否存在
- 检查 `RunActionSets/` 目录及 `.d6a` 文件数量
- 创建并安装 udev 规则 `99-usb-zigbee.rules`，将 USB 串口绑定为 `/dev/ttyUSB0`
- 生成并安装两个 systemd 服务：
  - `startup_zigbee.service` → 运行 `main.py`
  - `startup_toggle.service` → 运行 `toggle.py`
- 启动并设置开机自启
- 打印两个服务的运行状态

`init.sh` 会自动获取自身所在目录作为 `PROJECT_DIR`，**项目可放在任意目录**。



### iv. 查看日志

```bash
# 主程序日志
journalctl -u startup_zigbee -f

# 按键切换服务日志
journalctl -u startup_toggle -f
```



### v. 手动启停服务

```bash
sudo systemctl stop startup_zigbee
sudo systemctl start startup_zigbee
sudo systemctl restart startup_zigbee
```



## c. 串口协议说明

主程序接收以 `!` 结尾的帧，支持两类指令：

### i. 动作指令

格式：`Action:XXYYID!`

- `XX`：动作组编号（两位，见 `config.py` 中 `ACTION_MAP`）
- `YY`：执行次数（两位，`00` 表示循环执行）
- `ID`：机器人 ID（单个字符；`A` 为广播，所有机器人响应）

示例：

```bash
Action:01012!   # 机器人2 执行 01 号动作 1 次
Action:29002!   # 机器人2 执行 29 号动作（dance01）2 次
Action:3500A!   # 广播：执行 35 号动作，循环
```



### ii. 舵机指令

格式：`Set:舵机ID,位置,时长!`

示例：

```bash
Set:1,500,1000!   # 1 号舵机在 1000ms 内转到 500 位置
```



### iii. 特殊动作编号

| 编号   | 含义         |
| :----- | :----------- |
| `INF1` | 开启信息回传 |
| `INF0` | 关闭信息回传 |
| `0000` | 停止当前动作 |



## d. 配置说明（`config.py`）

| 配置项                | 说明                                            |
| :-------------------- | :---------------------------------------------- |
| `ROBOT_ID`            | 机器人 ID，串口指令按此 ID 过滤                 |
| `SERIAL_PORT`         | 串口设备，默认 `/dev/ttyUSB0`                   |
| `SERIAL_BAUD_RATE`    | 波特率，默认 `9600`                             |
| `SERIAL_TIMEOUT`      | 串口读取超时，默认 `0.01` 秒                    |
| `ACTION_SET_PATH`     | 动作组目录，自动推导为 `<项目根>/RunActionSets` |
| `ZIGBEE_SERVICE_NAME` | 按键切换的服务名                                |
| `ACTION_MAP`          | 动作编号 → 动作文件名（不含 `.d6a`）映射        |



## e. 故障排查

**启动时动作组读取不到？**

查看 `main.py` 启动日志中的自检信息：

```bash
==================================================
项目根目录 : /home/hiwonder/ZigbeeControl
机器人ID   : 2
串口       : /dev/ttyUSB0 @ 9600
动作组目录 : /home/hiwonder/ZigbeeControl/RunActionSets
动作组文件 : 45 个 .d6a
==================================================
```



若提示“动作组目录不存在”，确认 `RunActionSets/` 与 `config.py` 在同一目录下。

**串口打不开？**

- 确认 USB 设备已插入，`ls -l /dev/serial/by-id/` 能看到 `usb-1a86_USB_Serial`
- 确认已运行 `sudo bash init.sh` 安装 udev 规则
- 确认当前用户在 `dialout` 组：`sudo usermod -aG dialout $USER`，重新登录生效

**按键无反应？**

- 确认 `startup_toggle.service` 为 active：`systemctl status startup_toggle`
- 确认 `toggle.py` 能 `import config`（服务 `WorkingDirectory` 应为项目根目录）



