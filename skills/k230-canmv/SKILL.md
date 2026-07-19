---
name: k230-canmv
description: "K230 CANMV 视觉模块开发，用于全国大学生电子设计竞赛。覆盖 CanMV IDE 使用、摄像头配置、MicroPython 图像处理、颜色识别追踪、KPU AI 模型部署、串口通信等。当你需要 K230 视觉模块开发、CanMV 编程、或电赛视觉题（颜色/形状/物体识别、循线、AprilTag 等）时使用此 skill。"
---

# K230 CANMV 电赛视觉模块开发

K230 是嘉楠科技 RISC-V 双核 AI 芯片，运行 CanMV 固件(MicroPython)，是电赛视觉题的常用方案。

## 快速开始

### 基础模板

```python
import time, math
from machine import UART, Pin, Timer, LED
from media.sensor import *
from media.display import *
from media.media import *

# ============ 摄像头初始化 ============
sensor = Sensor()                           # 创建摄像头对象
sensor.reset()                              # 复位
sensor.set_framesize(SENSOR_QVGA)           # QVGA(320x240) 或 VGA(640x480)
sensor.set_pixformat(SENSOR_RGB565)         # RGB565 或 GRAYSCALE
# sensor.set_hmirror(True)                  # 水平镜像（需要时打开）
# sensor.set_vflip(True)                    # 垂直翻转

# ============ 显示初始化 ============
Display.init(Display.ST7701, to_ide=True)   # IDE 显示 / ST7701 为 K230 默认 LCD
MediaManager.init()                         # 初始化 media 管理器
sensor.run()                                # 启动摄像头

# ============ 串口初始化(UART2 连接主控) ============
uart = UART(2, baudrate=115200, bits=UART.EIGHTBITS,
            parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)

clock = time.clock()

# ============ 主循环 ============
while True:
    clock.tick()
    img = sensor.snapshot()                 # 拍摄一帧
    # 你的图像处理代码...
    Display.show_image(img)                 # 显示到屏幕
    print(clock.fps())                      # 打印帧率
```

### 常用分辨率

| 分辨率 | 参数 | 宽x高 | 适用场景 |
|--------|------|-------|----------|
| QVGA | `SENSOR_QVGA` | 320x240 | 速度快，适合实时追踪 |
| VGA | `SENSOR_VGA` | 640x480 | 精度与速度平衡 |
| HD | `SENSOR_HD` | 1280x720 | 高精度识别 |

## 图像处理核心 API

### 颜色识别与追踪

电赛最常见的任务之一——识别特定颜色的物体并追踪。

```python
# ---- 颜色阈值 (LAB 色彩空间) ----
# 常用 LAB 阈值 (需根据实际光线标定!)
THRESHOLDS = {
    "red":    [(0, 80, 20, 80, -10, 80)],     # 红色
    "green":  [(0, 80, -80, -10, -10, 30)],    # 绿色
    "blue":   [(0, 80, -20, 80, -80, -10)],    # 蓝色
    "yellow": [(30, 100, -20, 20, 20, 80)],    # 黄色
    "white":  [(85, 100, -20, 20, -20, 20)],   # 白色
    "black":  [(0, 30, -20, 20, -20, 20)],     # 黑色
}

def find_largest_blob(img, thresholds, min_pixels=200):
    """找到最大色块并返回中心坐标和面积"""
    blobs = img.find_blobs(thresholds, pixels_threshold=min_pixels,
                           area_threshold=min_pixels, merge=True)
    if blobs:
        largest = max(blobs, key=lambda b: b.area())
        return largest.cx(), largest.cy(), largest.area(), largest.rect()
    return None

# 使用示例: 追踪红色物体
result = find_largest_blob(img, THRESHOLDS["red"])
if result:
    cx, cy, area, rect = result
    img.draw_rectangle(rect, color=(255, 0, 0))   # 画框
    img.draw_cross(cx, cy, color=(255, 0, 0))     # 画十字
    img.draw_string(cx, cy, f"({cx},{cy})")        # 标注坐标
```

### 循线算法

```python
def line_following(img, threshold=THRESHOLDS["black"], roi=None):
    """
    黑线循迹: 找到图像中黑色线条的中心偏移
    返回: 偏差角度 (正值右偏, 负值左偏)
    如果 roi 指定, 只在该区域内检测 (通常取图像下半部分)
    """
    if roi is None:
        roi = (0, img.height()//2, img.width(), img.height()//2)

    blobs = img.find_blobs(threshold, roi=roi, pixels_threshold=100,
                           area_threshold=100, merge=True)

    if not blobs:
        return None

    largest = max(blobs, key=lambda b: b.area())
    cx = largest.cx()
    # 计算偏离中心的偏差 (正负表示方向)
    deviation = cx - img.width() // 2
    return deviation

# 转换为串口发送格式
def send_line_data(uart, deviation, fps):
    """发送循线偏差数据到主控"""
    data = bytearray([0xAA, 0x55,                  # 帧头
                      (deviation >> 8) & 0xFF,      # 高字节
                      deviation & 0xFF,             # 低字节
                      fps & 0xFF,                   # 帧率
                      0x0D, 0x0A])                  # 帧尾
    uart.write(data)
```

### 形状检测

```python
def detect_rectangles(img, threshold, min_density=0.5):
    """检测矩形: 返回所有矩形角点列表"""
    rects = img.find_rects(threshold=threshold)
    result = []
    for r in rects:
        if r.density() > min_density:
            corners = r.corners()
            img.draw_rectangle(r.rect(), color=(0, 255, 0))
            result.append(corners)
    return result

def detect_circles(img, threshold, roi=None):
    """检测圆形: 返回所有圆形 (x, y, r) 列表"""
    circles = img.find_circles(threshold=threshold, roi=roi,
                               x_margin=10, y_margin=10,
                               r_margin=10, r_min=5, r_max=100)
    result = []
    for c in circles:
        img.draw_circle(c.x(), c.y(), c.r(), color=(255, 0, 0))
        result.append((c.x(), c.y(), c.r()))
    return result

def detect_lines(img, threshold):
    """线段检测: 返回所有线段 ((x1,y1),(x2,y2)) 列表"""
    lines = img.find_lines(threshold=threshold, theta_margin=15,
                           rho_margin=15)
    for l in lines:
        img.draw_line(l.x1(), l.y1(), l.x2(), l.y2(), color=(0, 0, 255))
    return lines
```

### AprilTag / 二维码检测

电赛常考——识别特定标记码并返回坐标/角度。

```python
def detect_apriltags(img, families=image.TAG36H11):
    """检测 AprilTag 并返回 (id, cx, cy, angle)"""
    tags = img.find_apriltags(families=families)
    result = []
    for tag in tags:
        rect = tag.rect()
        img.draw_rectangle(rect, color=(0, 255, 0))
        img.draw_cross(tag.cx(), tag.cy(), color=(255, 0, 0))
        img.draw_string(tag.cx(), tag.cy(), str(tag.id()))
        result.append({
            'id': tag.id(),
            'cx': tag.cx(), 'cy': tag.cy(),
            'angle': tag.rotation(),
            'corners': tag.corners()
        })
    return result

def detect_qrcodes(img):
    """检测二维码并返回内容"""
    codes = img.find_qrcodes()
    for code in codes:
        img.draw_rectangle(code.rect(), color=(255, 0, 0))
        # code.payload() 是二维码内容
    return [(c.payload(), c.rect()) for c in codes]
```

## KPU (AI 加速器) 使用

K230 内置 KPU，可运行轻量级神经网络模型。

```python
from libs.PipeLine import PipeLine
import ujson

# 加载 kmodel
pl = PipeLine(rgb888p_size=[224, 224], display_mode=0)
pl.create(v_ml=50)  # v_ml: 模型大小 M

# 每帧推理
while True:
    img = sensor.snapshot()
    res = pl.run(img)        # 返回字典
    if res:
        print(res)           # {'class': 'cat', 'score': 0.95}
```

### 常用模型场景

| 任务 | 典型模型 | 分辨率 | 帧率(约) |
|------|---------|--------|----------|
| 人脸检测 | YOLO-Fastest | 224x224 | 25fps |
| 数字识别 | LeNet / MobileNet | 28x28 | 40fps |
| 物体分类 | MobileNetV2 | 224x224 | 20fps |
| 手势识别 | 自定义CNN | 128x128 | 30fps |

### 模型部署流程

1. 在 PC 上训练模型 (TensorFlow/PyTorch)
2. 导出为 ONNX 或 TFLite
3. 使用 K230 SDK 中的 `nncase` 工具转为 `.kmodel`
4. 将 `.kmodel` 拷贝到 SD 卡
5. 在 MicroPython 中加载使用

## 串口通信协议 (与主控MCU)

### 推荐的通用帧格式

```
帧头(2B) + 帧ID(1B) + 数据长度(1B) + 数据(NB) + 校验(1B) + 帧尾(2B)
0xAA 0x55   0x01      N            ...        XOR      0x0D 0x0A
```

```python
class Protocol:
    """帧格式: AA 55 [CMD] [LEN] [DATA...] [XOR] 0D 0A"""
    HEAD = b'\xAA\x55'
    TAIL = b'\x0D\x0A'

    @staticmethod
    def pack(cmd, data=b''):
        payload = bytes([cmd, len(data)]) + data
        checksum = 0
        for b in payload:
            checksum ^= b
        return Protocol.HEAD + payload + bytes([checksum]) + Protocol.TAIL

    @staticmethod
    def send_coords(uart, x, y, flag=0):
        """发送坐标数据 (x:2B, y:2B, flag:1B)"""
        data = bytes([(x>>8)&0xFF, x&0xFF, (y>>8)&0xFF, y&0xFF, flag])
        uart.write(Protocol.pack(0x01, data))

    @staticmethod
    def send_target(uart, id, cx, cy, angle):
        """发送目标信息 (AprilTag 等)"""
        data = bytes([id, (cx>>8)&0xFF, cx&0xFF,
                          (cy>>8)&0xFF, cy&0xFF,
                          angle & 0xFF])
        uart.write(Protocol.pack(0x02, data))
```

## 常用技巧

### 1. 多区域 ROI 检测

```python
def multi_roi_detect(img, threshold):
    """将画面分为左中右三区分别检测"""
    w = img.width() // 3
    rois = [(0, 0, w, img.height()),           # 左区
            (w, 0, w, img.height()),           # 中区
            (w*2, 0, w, img.height())]         # 右区

    results = []
    for i, roi in enumerate(rois):
        blobs = img.find_blobs(threshold, roi=roi)
        if blobs:
            results.append((i, blobs))
    return results
```

### 2. 光线自适应阈值

```python
def auto_threshold(img):
    """根据画面亮度动态调整颜色阈值"""
    stats = img.get_statistics()
    # stats.mean() 返回 LAB 均值
    return stats.mean()  # 用于动态调整判断条件
```

### 3. 直接操控 GPIO/LED

```python
from machine import Pin

led = Pin(52, Pin.OUT, value=0)     # 板载 LED
led.value(1)                         # 亮
led.value(0)                         # 灭

# 按键检测
key = Pin(53, Pin.IN, Pin.PULL_UP)
if key.value() == 0:
    print("按键按下")
```

## 调试模式

在 CanMV IDE 中运行代码时，可按以下方式快速调试:

```python
# 保存单帧用于分析阈值
def save_debug_frame(img, filename="debug.jpg"):
    img.save(filename, quality=95)
    print(f"Saved: {filename}")

# 阈值编辑器模式 (IDE 自带)
# CanMV IDE → 工具 → 机器视觉 → 阈值编辑器
# 拖动滑块获得最佳阈值，然后复制到代码中
```

## 电赛常见题型速查

| 题型 | 关键 API | 核心函数 |
|------|---------|----------|
| 颜色追踪小车 | `find_blobs` | `find_largest_blob()` |
| 循线小车 | `find_blobs` + ROI | `line_following()` |
| 物体分拣 | `find_blobs` + 颜色/形状 | 多阈值检测 + 坐标发送 |
| 手势/数字识别 | KPU + kmodel | `pl.run()` |
| 视觉导航 (AprilTag) | `find_apriltags` | `detect_apriltags()` |
| 二维码读取 | `find_qrcodes` | `detect_qrcodes()` |

## 注意事项

- 帧率要求高时优先降低分辨率，而非简化算法
- 颜色阈值必须实测标定，不要照搬网络值
- 串口通信务必定义帧头和校验，防止错帧
- KPU 模型尽量用 int8 量化，速度和精度兼顾
- 上电后延时 500ms 再初始化摄像头，避免供电不稳
