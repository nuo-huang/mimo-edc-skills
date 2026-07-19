---
name: openmv
description: "OpenMV 视觉模块开发，用于全国大学生电子设计竞赛。覆盖 OpenMV IDE 使用、摄像头配置、MicroPython 图像处理、颜色识别追踪、循线、AprilTag/二维码检测、模板匹配、串口通信、舵机控制等。当你需要 OpenMV 摄像头开发（STM32F4/H7 系列）、写视觉算法、或电赛视觉题时使用此 skill。"
---

# OpenMV 电赛视觉模块开发

OpenMV 是基于 STM32 (F4/H7) 的 MicroPython 机器视觉模块，电赛视觉题最常用的平台之一。

## 快速开始

### 基础模板 (OpenMV IDE)

```python
import sensor, image, time, math
from pyb import UART, LED, Pin, Servo, Timer

# ============ 摄像头初始化 ============
sensor.reset()
sensor.set_pixformat(sensor.RGB565)     # RGB565 / GRAYSCALE
sensor.set_framesize(sensor.QVGA)       # QVGA(320x240) / VGA(640x480) / QQVGA(160x120)
sensor.skip_frames(time=2000)           # 跳过初始帧，等待自动调节
sensor.set_auto_gain(False)             # 关闭自动增益（颜色识别时推荐关闭）
sensor.set_auto_whitebal(False)         # 关闭自动白平衡
# sensor.set_windowing(roi)             # 开窗（减少视场角,提高帧率）

clock = time.clock()

# ============ 串口 (P4 TX/RX 或 P1 TX/RX) ============
uart = UART(3, 115200)                  # UART3: P4(TX) P5(RX)
uart.init(115200, bits=8, parity=None, stop=1)

# ============ 板载 LED ============
red_led   = LED(1)
green_led = LED(2)
blue_led  = LED(3)

# ============ 主循环 ============
while True:
    clock.tick()
    img = sensor.snapshot()             # 拍摄一帧
    # 你的图像处理代码...
    print(clock.fps())
```

### 常用分辨率与帧率

| 分辨率 | 尺寸 | 帧率(约) | 适用场景 |
|--------|------|----------|----------|
| QQVGA | 160x120 | 80fps | 极速追踪、简单色块 |
| QVGA | 320x240 | 40fps | 通用推荐 |
| VGA | 640x480 | 20fps | 精细识别 |
| SVGA | 800x600 | 10fps | 高精度模板匹配 |
| SXGA | 1280x1024 | 5fps | 静态拍照分析 |

### 开窗提高帧率

```python
# 只采集画面中央区域，大幅提升帧率
sensor.set_windowing((80, 40, 160, 120))  # (x, y, w, h)
```

## 图像处理核心 API

### 颜色识别与追踪

电赛最重要的功能——找色块。

```python
# ---- 颜色阈值 (LAB 色彩空间) ----
# 使用 OpenMV IDE → 工具 → 机器视觉 → 阈值编辑器 标定
THRESHOLDS = {
    "red":    [(30, 76, 16, 74, 9, 55)],      # 红色
    "green":  [(39, 69, -66, -22, 12, 39)],    # 绿色
    "blue":   [(21, 71, -33, 14, -69, -24)],   # 蓝色
    "yellow": [(58, 95, -36, -3, 53, 72)],     # 黄色
    "white":  [(80, 100, -16, 11, -12, 17)],   # 白色
    "black":  [(0, 29, -14, 25, -5, 26)],      # 黑色
}

def find_largest_blob(img, thresholds, area_min=200, merge=True, margin=5):
    """找到最大色块，返回 (blob 或 None)"""
    blobs = img.find_blobs(thresholds, pixels_threshold=area_min,
                           area_threshold=area_min, merge=merge, margin=margin)
    if blobs:
        return max(blobs, key=lambda b: b.area())
    return None

# ---- 使用示例: 追踪红色物体并画框 ----
while True:
    img = sensor.snapshot()
    blob = find_largest_blob(img, THRESHOLDS["red"])

    if blob:
        img.draw_rectangle(blob.rect(), color=(255, 0, 0))
        img.draw_cross(blob.cx(), blob.cy(), color=(255, 0, 0), size=10)
        img.draw_string(blob.cx(), blob.cy() - 10,
                        "(%d,%d)" % (blob.cx(), blob.cy()),
                        color=(255, 255, 255))
        # blob 常用属性:
        # blob.cx(), blob.cy()   → 中心坐标
        # blob.w(), blob.h()     → 宽高
        # blob.area()            → 面积(像素数)
        # blob.rotation_deg()    → 旋转角度(0-360)
        # blob.elongation()      → 长宽比
        # blob.roundness()       → 圆度(0-1, 越接近1越圆)
        # blob.code()            → 色块编号(1/2/4/8 = 含第几个阈值)
```

### 多色块同时追踪

```python
def track_multi_colors(img, color_configs):
    """
    color_configs = [
        {"threshold": THRESHOLDS["red"],   "draw_color": (255,0,0),   "name": "red"},
        {"threshold": THRESHOLDS["green"], "draw_color": (0,255,0),   "name": "green"},
        {"threshold": THRESHOLDS["blue"],  "draw_color": (0,0,255),   "name": "blue"},
    ]
    返回: [(name, cx, cy, area), ...]
    """
    results = []
    for cfg in color_configs:
        blobs = img.find_blobs([cfg["threshold"]], pixels_threshold=100,
                                area_threshold=100, merge=True)
        for b in blobs:
            img.draw_rectangle(b.rect(), color=cfg["draw_color"])
            img.draw_string(b.cx(), b.cy(), cfg["name"], color=cfg["draw_color"])
            results.append((cfg["name"], b.cx(), b.cy(), b.area(), b.rotation_deg()))
    return results
```

### 循线算法

```python
def line_following(img, threshold, roi=None):
    """
    黑线/白线循迹
    返回: (偏差, 角度) 或 None
    偏差 = 线段中心 x 与画面中心的差值
    如果指定 roi, 只在该区域检测
    """
    if roi is None:
        # 默认取图像下半部分 (线在近处)
        roi = (0, img.height()//2, img.width(), img.height()//2)

    lines = img.find_lines(threshold=threshold, roi=roi,
                           theta_margin=15, rho_margin=15)

    if not lines:
        return None

    # 取最长线段或所有线段平均
    longest = max(lines, key=lambda l: l.length())
    # longest.x1(), longest.y1(), longest.x2(), longest.y2()
    # longest.theta()  → 角度 (0-179°)

    mid_x = (longest.x1() + longest.x2()) // 2
    deviation = mid_x - img.width() // 2  # 正值右偏, 负值左偏

    return deviation, longest.theta()
```

### 形状检测

```python
def detect_rectangles(img, threshold, density_min=0.4):
    """检测矩形，返回角点列表"""
    rects = img.find_rects(threshold=threshold)
    result = []
    for r in rects:
        if r.density() > density_min:
            img.draw_rectangle(r.rect(), color=(0, 255, 0))
            # r.corners() → [(x0,y0),(x1,y1),(x2,y2),(x3,y3)]
            # r.magnitude() → 面积
            result.append(r)
    return result

def detect_circles(img, threshold, r_min=2, r_max=100):
    """检测圆形，返回 (x, y, r) 列表"""
    circles = img.find_circles(threshold=threshold,
                               x_margin=10, y_margin=10,
                               r_margin=10,
                               r_min=r_min, r_max=r_max)
    for c in circles:
        img.draw_circle(c.x(), c.y(), c.r(), color=(255, 0, 0))
        img.draw_cross(c.x(), c.y(), color=(255, 0, 0))
    return [(c.x(), c.y(), c.r(), c.magnitude()) for c in circles]
```

### AprilTag 检测

电赛常用于视觉定位和导航。

```python
def detect_apriltags(img, families=image.TAG36H11):
    """
    返回: [{'id': id, 'cx': cx, 'cy': cy,
            'x_trans': x, 'y_trans': y, 'z_trans': z,
            'x_rot': rx, 'y_rot': ry, 'z_rot': rz}, ...]
    """
    tags = img.find_apriltags(families=families)
    results = []
    for tag in tags:
        img.draw_rectangle(tag.rect(),  color=(255, 0, 0))
        img.draw_cross(tag.cx(), tag.cy(), color=(0, 255, 0))
        img.draw_string(tag.cx(), tag.cy(),  "ID:%d" % tag.id())

        results.append({
            'id':          tag.id(),
            'cx':          tag.cx(),
            'cy':          tag.cy(),
            'x_trans':     tag.x_translation(),   # 相对相机坐标 (cm)
            'y_trans':     tag.y_translation(),
            'z_trans':     tag.z_translation(),
            'x_rot':       tag.x_rotation(),      # 弧度
            'y_rot':       tag.y_rotation(),
            'z_rot':       tag.z_rotation(),
        })
    return results
```

### 二维码 / 条形码检测

```python
def detect_qrcodes(img):
    """返回: [(payload, rect), ...]"""
    codes = img.find_qrcodes()
    for code in codes:
        img.draw_rectangle(code.rect(), color=(255, 0, 0))
        print(code.payload())  # 二维码内容
    return [(c.payload(), c.rect()) for c in codes]

def detect_barcodes(img):
    """条形码检测"""
    codes = img.find_barcodes()
    for code in codes:
        img.draw_rectangle(code.rect(), color=(0, 255, 0))
    return codes
```

### 模板匹配 (Template Matching)

快速找已知图案位置，常用于识别数字/符号。

```python
# 预先保存模板图片到 SD 卡
# 使用 OpenMV IDE → 工具 → 保存模板图片

# 加载模板
template = image.Image("template.pgm")          # pgm 格式, 灰度图
# 或使用多个模板
templates = ["0.pgm", "1.pgm", "2.pgm",
             "3.pgm", "4.pgm", "5.pgm",
             "6.pgm", "7.pgm", "8.pgm", "9.pgm"]

def template_match(img, template, threshold=0.7):
    """单模板匹配，返回最佳匹配位置"""
    # 注意: 模板匹配需要 RGB565 → GRAYSCALE
    r = img.find_template(template, threshold,
                          step=4, search=image.SEARCH_EX)
    if r:
        img.draw_rectangle(r, color=(255, 0, 0))
        return r
    return None

def multi_template_match(img, templates, threshold=0.7):
    """多模板匹配数字识别"""
    best_id = -1
    best_corr = 0
    best_r = None

    for i, tpl in enumerate(templates):
        r = img.find_template(tpl, threshold,
                              step=4, search=image.SEARCH_EX)
        if r and tpl.correlation() > best_corr:
            best_corr = tpl.correlation()
            best_id = i
            best_r = r

    if best_r:
        img.draw_rectangle(best_r, color=(0, 255, 0))
    return best_id, best_r
```

## 串口通信 (与主控 MCU)

### 简洁协议 (适合快速传输)

```python
# ---- 帧格式: 0xAA 0x55 [CMD] [DATA...] 0x0D 0x0A ----
def uart_send_blob(uart, cmd, cx, cy, area, rotation=0):
    """发送色块信息: 11 字节"""
    data = bytes([
        0xAA, 0x55,                     # 帧头
        cmd,                            # 命令字
        (cx >> 8) & 0xFF, cx & 0xFF,    # cx: 2B
        (cy >> 8) & 0xFF, cy & 0xFF,    # cy: 2B
        (area >> 8) & 0xFF, area & 0xFF,# area: 2B
        rotation & 0xFF,                # rotation: 1B
        0x0D, 0x0A                      # 帧尾
    ])
    uart.write(data)

def uart_send_devi(uart, deviation, angle):
    """发送循线偏差: 8 字节"""
    data = bytes([
        0xAA, 0x55,
        0x02,                           # 循线命令
        (deviation >> 8) & 0xFF, deviation & 0xFF,
        (angle >> 8) & 0xFF, angle & 0xFF,
        0x0D, 0x0A
    ])
    uart.write(data)
```

### 完整协议 (带校验, 推荐)

```python
class UARTProtocol:
    """AA 55 [CMD] [LEN] [DATA] [XOR] 0D 0A"""

    HEAD = b'\xAA\x55'
    TAIL = b'\x0D\x0A'

    CMD_BLOB  = 0x01     # 色块数据
    CMD_LINE  = 0x02     # 循线数据
    CMD_TAG   = 0x03     # AprilTag 数据
    CMD_QR    = 0x04     # 二维码内容

    @staticmethod
    def _xor(data):
        r = 0
        for b in data:
            r ^= b
        return r

    @staticmethod
    def pack(cmd, payload):
        frame = bytes([cmd, len(payload)]) + payload
        checksum = UARTProtocol._xor(frame)
        return UARTProtocol.HEAD + frame + bytes([checksum]) + UARTProtocol.TAIL

    @staticmethod
    def send_blob(uart, cx, cy, area, rot=0):
        payload = bytes([(cx>>8)&0xFF, cx&0xFF,
                         (cy>>8)&0xFF, cy&0xFF,
                         (area>>8)&0xFF, area&0xFF,
                         rot&0xFF])
        uart.write(UARTProtocol.pack(UARTProtocol.CMD_BLOB, payload))

    @staticmethod
    def send_apriltag(uart, tag_id, cx, cy, z_trans):
        payload = bytes([tag_id,
                         (cx>>8)&0xFF, cx&0xFF,
                         (cy>>8)&0xFF, cy&0xFF,
                         (int(z_trans)>>8)&0xFF, int(z_trans)&0xFF])
        uart.write(UARTProtocol.pack(UARTProtocol.CMD_TAG, payload))
```

## 舵机与 GPIO 控制

OpenMV 可以直接控制舵机和 GPIO，无需主控即可完成简单执行任务。

### 舵机控制 (PWM)

```python
# OpenMV 的 P7、P8、P9 可输出 PWM
servo = Servo(1)  # P7 → Servo(1),  P8 → Servo(2),  P9 → Servo(3)

# 角度控制 (0~180°)
servo.angle(90)                       # 居中
servo.angle(0)                        # 最左
servo.angle(180)                      # 最右

# 微秒脉宽控制 (更精确)
servo.pulse_width(1500)               # 1500us = 90° (通常)
# servo.pulse_width(500)              # 0°
# servo.pulse_width(2500)             # 180°
```

### 视觉 + 舵机追踪示例

```python
import sensor, image, time
from pyb import Servo

sensor.reset()
sensor.set_pixformat(sensor.RGB565)
sensor.set_framesize(sensor.QVGA)
sensor.skip_frames(time=2000)

servo_x = Servo(1)   # 水平舵机
servo_y = Servo(2)   # 垂直舵机
servo_x.angle(90)
servo_y.angle(90)

threshold_red = [(30, 76, 16, 74, 9, 55)]
SCREEN_CX = 160
SCREEN_CY = 120

while True:
    img = sensor.snapshot()
    blobs = img.find_blobs(threshold_red, pixels_threshold=200, merge=True)

    if blobs:
        b = max(blobs, key=lambda b: b.area())
        img.draw_rectangle(b.rect())
        img.draw_cross(b.cx(), b.cy())

        # 比例控制, 将色块保持在画面中心
        error_x = b.cx() - SCREEN_CX
        error_y = b.cy() - SCREEN_CY

        # 简单的 P 控制
        new_angle_x = 90 - error_x * 0.1    # 比例系数
        new_angle_y = 90 - error_y * 0.1

        # 限制角度范围
        new_angle_x = max(0, min(180, new_angle_x))
        new_angle_y = max(0, min(180, new_angle_y))

        servo_x.angle(new_angle_x)
        servo_y.angle(new_angle_y)
```

### GPIO 输入输出

```python
from pyb import Pin

# 输出: 控制 LED / 继电器
pin_out = Pin('P0', Pin.OUT_PP)
pin_out.high()     # 3.3V
pin_out.low()      # 0V

# 输入: 按键 / 光电开关
pin_in = Pin('P1', Pin.IN, Pin.PULL_UP)
if pin_in.value() == 0:     # 按下为低电平 (有上拉)
    print("触发!")

# 按键中断
def callback(line):
    print("按键按下!")

from pyb import ExtInt
ext = ExtInt(Pin('P1'), ExtInt.IRQ_FALLING, Pin.PULL_UP, callback)
```

## 实用技巧

### 1. 多 ROI 分区检测

```python
def multi_roi_detect(img, threshold):
    """将画面分为左中右三个区域分别检测色块"""
    w = img.width() // 3
    roi_list = [
        (0,   0, w, img.height()),      # 左
        (w,   0, w, img.height()),      # 中
        (w*2, 0, w, img.height()),      # 右
    ]

    results = []
    for i, roi in enumerate(roi_list):
        blobs = img.find_blobs(threshold, roi=roi,
                               pixels_threshold=50, merge=True)
        if blobs:
            for b in blobs:
                img.draw_rectangle(b.rect())
                results.append((i, b))   # (区域编号, blob)
    return results
```

### 2. 帧率优化技巧

```python
# 技巧1: 降低分辨率
sensor.set_framesize(sensor.QQVGA)      # 160x120 → 80fps

# 技巧2: 开窗
sensor.set_windowing((80, 60, 160, 120)) # 只看中心区域

# 技巧3: 灰度图更快
sensor.set_pixformat(sensor.GRAYSCALE)   # 不需要颜色时

# 技巧4: 跳帧 (每 N 帧处理一次)
frame_count = 0
while True:
    img = sensor.snapshot()
    frame_count += 1
    if frame_count % 3 != 0:
        continue        # 跳过不处理的帧
    # 处理...
```

### 3. 拍照保存 (现场调试)

```python
# 按条件保存图片到 SD 卡, 用于赛后分析
import os
IMG_DIR = "/debug"
try:
    os.mkdir(IMG_DIR)
except OSError:
    pass

img = sensor.snapshot()
img.save("%s/cap_%d.jpg" % (IMG_DIR, time.ticks_ms()), quality=95)
```

### 4. 掉电数据保存

```python
# 使用 pyb.Flash 保存参数 (不依赖 SD 卡)
from pyb import Flash

flash = Flash()
# 最后 4KB 可以用来存参数
PARAM_ADDR = 0x08000000 + 0x100000 - 4096  # 末扇区

def save_params(data_bytes):
    flash.write(PARAM_ADDR, data_bytes)

def load_params(size=256):
    return flash.read(PARAM_ADDR, size)
```

## 电赛常见题型速查

| 题型 | 关键 API | 模式 |
|------|---------|------|
| 颜色追踪瞄准 | `find_blobs` + Servo | 找最大色块 → 舵机追踪 |
| 循线小车 | `find_lines` + ROI | 下半区找线 → 发偏差 |
| 物体分拣 | `find_blobs` 多阈值 | 识别颜色/形状 → 串口发坐标 |
| 视觉巡线导航 | `find_apriltags` | 检测 Tag → 发位姿 |
| 数字/字符识别 | 模板匹配 / NNC | 加载模板库 → 比对 |
| 二维码信息读取 | `find_qrcodes` | 读 payload → 串口发文字 |
| 光流追踪 | `find_displacement` | 帧间位移 → 测距/测速 |

## 硬件注意事项

- **供电**: OpenMV 需要 3.3V~5V，USB 供电即可。接舵机时必须外部供电，不能从 OpenMV 取电！
- **SD 卡**: 保存模板、拍照、固件升级需要 SD 卡 (FAT32, ≤32GB)
- **镜头**: 标配 2.8mm 镜头，可换广角/长焦。同型号镜头需重新标定阈值
- **发热**: H7 系列长时间运行会发热，帧率越高越热，必要时降帧
- **I/O 电平**: 3.3V，接 5V 设备需要电平转换

## 与 K230/CANMV 的区别

| 特性 | OpenMV (H7) | K230 CANMV |
|------|-------------|------------|
| 优势 | 生态成熟, 文档全, 库最丰富 | AI 加速(KPU), 帧率高 |
| 劣势 | 无硬件 AI, 模板匹配慢 | 生态较新, 库不够完善 |
| 选型建议 | 传统视觉题 (颜色/形状/循线/Tag) | 需要 AI 推理的题 (物体分类/检测) |
