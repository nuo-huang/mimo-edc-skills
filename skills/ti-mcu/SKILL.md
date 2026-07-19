---
name: ti-mcu
description: "TI MCU 嵌入式开发，用于全国大学生电子设计竞赛。覆盖 TI TM4C123 (Tiva C) / C2000 / MSP430 系列的 Keil/CCS 开发、外设驱动(GPIO/Timer/PWM/ADC/UART/I2C/SPI)、PID 控制算法、电机驱动、传感器读取、与 K230/视觉模块通信等。当你需要开发 TI 单片机、写外设驱动、调 PID 参数、或与视觉模块联调时使用此 skill。"
---

# TI MCU 电赛嵌入式开发

TI 竞赛常用 MCU 系列: TM4C123GH6PM (Tiva C, Cortex-M4F)、TMS320F28335 (C2000 DSP)、MSP430 系列。

## 平台速查

| 系列 | 内核 | IDE | 调试器 | 电赛常见用途 |
|------|------|-----|--------|-------------|
| TM4C123G | ARM Cortex-M4F @ 80MHz | Keil MDK / CCS | Stellaris ICDI | 运动控制、传感器采集 |
| TMS320F28335 | C28x DSP @ 150MHz | CCS | XDS100v2 | 电力电子、电机控制 |
| MSP430F5529 | MSP430 @ 25MHz | CCS / IAR | eZ-FET | 低功耗采集、传感器节点 |

**本 skill 以 TM4C123 (Keil MDK) 为主要示例**，代码模式适用于所有 TI MCU。

## 快速开始 (TM4C123 + Keil MDK)

### 工程模板 main.c

```c
#include <stdint.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"        // 器件头文件
#include "inc/hw_memmap.h"        // 外设基址宏
#include "inc/hw_types.h"
#include "driverlib/sysctl.h"     // 系统时钟
#include "driverlib/gpio.h"       // GPIO
#include "driverlib/timer.h"      // 定时器
#include "driverlib/uart.h"       // 串口
#include "driverlib/adc.h"        // ADC
#include "driverlib/pwm.h"        // PWM
#include "driverlib/pin_map.h"    // 引脚映射
#include "driverlib/interrupt.h"  // 中断

// ============ 系统时钟初始化 ============
void SystemClockInit(void) {
    // 设置主频为 80MHz (使用 16MHz 外部晶振 + PLL)
    SysCtlClockSet(SYSCTL_SYSDIV_2_5 | SYSCTL_USE_PLL |
                   SYSCTL_OSC_MAIN | SYSCTL_XTAL_16MHZ);
}

// ============ 主函数 ============
int main(void) {
    SystemClockInit();
    // 初始化外设...
    while (1) {
        // 主循环
    }
}
```

### 中断优先级分组 (Keil)

```c
// 在 main() 开头调用
IntMasterEnable();                          // 全局中断使能
IntPrioritySet(INT_TIMER0A, 0x00);          // 最高优先级
IntPrioritySet(INT_UART2,   0x20 << 5);     // 中等优先级
```

## 核心外设驱动

### 1. GPIO (输入/输出)

```c
// ---- 输出: LED 控制 ----
void LED_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOF);
    while (!SysCtlPeripheralReady(SYSCTL_PERIPH_GPIOF));
    GPIOPinTypeGPIOOutput(GPIO_PORTF_BASE, GPIO_PIN_1 | GPIO_PIN_2 | GPIO_PIN_3);
}

#define LED_RED    GPIO_PIN_1
#define LED_BLUE   GPIO_PIN_2
#define LED_GREEN  GPIO_PIN_3
#define LED_ON(p)  GPIOPinWrite(GPIO_PORTF_BASE, (p), (p))
#define LED_OFF(p) GPIOPinWrite(GPIO_PORTF_BASE, (p), 0)

// ---- 输入: 按键检测 ----
void Key_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOF);
    GPIOPinTypeGPIOInput(GPIO_PORTF_BASE, GPIO_PIN_0 | GPIO_PIN_4);
    GPIOPadConfigSet(GPIO_PORTF_BASE, GPIO_PIN_0 | GPIO_PIN_4,
                     GPIO_STRENGTH_2MA, GPIO_PIN_TYPE_STD_WPU);  // 内部上拉
}

#define KEY_SW1 (GPIOPinRead(GPIO_PORTF_BASE, GPIO_PIN_4) == 0)
#define KEY_SW2 (GPIOPinRead(GPIO_PORTF_BASE, GPIO_PIN_0) == 0)
```

### 2. 定时器 (精确延时 / 周期性中断)

```c
volatile uint32_t g_sysTick = 0;  // 毫秒计数值

// SysTick 定时器 (1ms 中断)
void SysTick_Init(void) {
    SysTickPeriodSet(SysCtlClockGet() / 1000 - 1);  // 1ms
    SysTickIntRegister(SysTick_Handler);
    SysTickIntEnable();
    SysTickEnable();
}

void SysTick_Handler(void) {
    g_sysTick++;
}

// 毫秒延时
void delay_ms(uint32_t ms) {
    uint32_t start = g_sysTick;
    while ((g_sysTick - start) < ms);
}

// ---- 通用定时器 (PWM 周期 / 编码器) ----
void Timer0A_Init(uint32_t period_us) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_TIMER0);
    TimerConfigure(TIMER0_BASE, TIMER_CFG_PERIODIC);
    TimerLoadSet(TIMER0_BASE, TIMER_A,
                 SysCtlClockGet() / 1000000 * period_us - 1);
    TimerIntRegister(TIMER0_BASE, TIMER_A, Timer0A_Handler);
    TimerIntEnable(TIMER0_BASE, TIMER_TIMA_TIMEOUT);
    TimerEnable(TIMER0_BASE, TIMER_A);
}
```

### 3. PWM (电机驱动 / 舵机)

```c
// ---- PWM 初始化 (PF1/M1PWM5, 用于舵机/电机) ----
void PWM_Init(uint32_t freq_hz) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_PWM1);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOF);
    while (!SysCtlPeripheralReady(SYSCTL_PERIPH_PWM1));

    GPIOPinConfigure(GPIO_PF1_M1PWM5);
    GPIOPinTypePWM(GPIO_PORTF_BASE, GPIO_PIN_1);

    uint32_t pwmClock = SysCtlClockGet();
    PWMClockSet(PWM1_BASE, PWM_SYSCLK_DIV_1);  // 不分频

    PWMGenConfigure(PWM1_BASE, PWM_GEN_2,
                    PWM_GEN_MODE_DOWN | PWM_GEN_MODE_NO_SYNC);
    PWMGenPeriodSet(PWM1_BASE, PWM_GEN_2, pwmClock / freq_hz);

    PWMPulseWidthSet(PWM1_BASE, PWM_OUT_5, 0);  // 初始占空比=0
    PWMOutputState(PWM1_BASE, PWM_OUT_5_BIT, true);
    PWMGenEnable(PWM1_BASE, PWM_GEN_2);
}

// 设置占空比 (0.0 ~ 1.0)
void PWM_SetDuty(uint32_t pwmBase, uint32_t pwmGen,
                 uint32_t pwmOut, float duty) {
    uint32_t period = PWMGenPeriodGet(pwmBase, pwmGen);
    PWMPulseWidthSet(pwmBase, pwmOut, (uint32_t)(period * duty));
}

// ---- 舵机专用 (50Hz, 占空比 0.5ms~2.5ms → 5%~12.5%) ----
void Servo_Init(void) {
    PWM_Init(50);  // 50Hz
}

void Servo_SetAngle(uint8_t angle_deg) {
    // 0° → 2.5%  (脉宽 0.5ms)
    // 180° → 12.5% (脉宽 2.5ms)
    float duty = 0.025f + angle_deg / 180.0f * 0.10f;
    PWM_SetDuty(PWM1_BASE, PWM_GEN_2, PWM_OUT_5, duty);
}
```

### 4. ADC (模拟量采集)

```c
#define ADC_CHANNELS    4
volatile uint32_t adc_values[ADC_CHANNELS];  // 四路 ADC 采样结果

void ADC_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_ADC0);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOE);
    while (!SysCtlPeripheralReady(SYSCTL_PERIPH_ADC0));

    // PE0~PE3 作为 ADC 输入 (AIN3/2/1/0)
    GPIOPinTypeADC(GPIO_PORTE_BASE, GPIO_PIN_0 | GPIO_PIN_1 |
                                     GPIO_PIN_2 | GPIO_PIN_3);

    ADCSequenceConfigure(ADC0_BASE, 0, ADC_TRIGGER_PROCESSOR, 0);
    ADCSequenceStepConfigure(ADC0_BASE, 0, 0, ADC_CTL_CH0);
    ADCSequenceStepConfigure(ADC0_BASE, 0, 1, ADC_CTL_CH1);
    ADCSequenceStepConfigure(ADC0_BASE, 0, 2, ADC_CTL_CH2);
    ADCSequenceStepConfigure(ADC0_BASE, 0, 3,
                             ADC_CTL_CH3 | ADC_CTL_IE | ADC_CTL_END);
    ADCSequenceEnable(ADC0_BASE, 0);
}

// 软件触发采样 (阻塞式)
void ADC_Sample(void) {
    ADCProcessorTrigger(ADC0_BASE, 0);
    while (!ADCIntStatus(ADC0_BASE, 0, false));
    ADCIntClear(ADC0_BASE, 0);
    ADCSequenceDataGet(ADC0_BASE, 0, adc_values);
}

// 或使用中断方式 (非阻塞)
void ADC0_Handler(void) {
    ADCIntClear(ADC0_BASE, 0);
    ADCSequenceDataGet(ADC0_BASE, 0, adc_values);
    // 处理数据...
}
```

### 5. UART (与 K230 通信)

```c
#define UART_RX_BUFFER_SIZE  64
volatile uint8_t  uart_rx_buf[UART_RX_BUFFER_SIZE];
volatile uint8_t  uart_rx_idx = 0;
volatile bool     uart_frame_ready = false;

// ---- UART2 初始化 (PA0=RX, PA1=TX) ----
void UART2_Init(uint32_t baud) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_UART2);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOA);
    while (!SysCtlPeripheralReady(SYSCTL_PERIPH_UART2));

    GPIOPinConfigure(GPIO_PA0_U2RX);
    GPIOPinConfigure(GPIO_PA1_U2TX);
    GPIOPinTypeUART(GPIO_PORTF_BASE, GPIO_PIN_0 | GPIO_PIN_1);

    UARTConfigSetExpClk(UART2_BASE, SysCtlClockGet(), baud,
                        UART_CONFIG_WLEN_8 | UART_CONFIG_STOP_ONE |
                        UART_CONFIG_PAR_NONE);

    UARTIntRegister(UART2_BASE, UART2_Handler);
    UARTIntEnable(UART2_BASE, UART_INT_RX | UART_INT_RT);
    IntEnable(INT_UART2);
}

// 数据发送
void UART2_Send(const uint8_t *data, uint32_t len) {
    for (uint32_t i = 0; i < len; i++) {
        UARTCharPut(UART2_BASE, data[i]);
    }
}

// 接收中断
void UART2_Handler(void) {
    uint32_t status = UARTIntStatus(UART2_BASE, true);
    UARTIntClear(UART2_BASE, status);

    while (UARTCharsAvail(UART2_BASE)) {
        uint8_t ch = UARTCharGet(UART2_BASE);

        if (uart_rx_idx >= UART_RX_BUFFER_SIZE) {
            uart_rx_idx = 0;    // 溢出保护
        }
        uart_rx_buf[uart_rx_idx++] = ch;

        // 检测帧尾 0x0D 0x0A
        if (uart_rx_idx >= 2 &&
            uart_rx_buf[uart_rx_idx-2] == 0x0D &&
            uart_rx_buf[uart_rx_idx-1] == 0x0A) {
            uart_frame_ready = true;
        }
    }
}

// 解析 K230 发来的坐标数据
typedef struct {
    int16_t x, y;
    uint8_t flag;
} VisionData;

bool ParseVisionData(const uint8_t *frame, uint32_t len, VisionData *out) {
    // AA 55 [CMD=01] [LEN=05] [xH xL yH yL flag] [XOR] 0D 0A
    if (len < 11 || frame[0] != 0xAA || frame[1] != 0x55) return false;
    if (frame[2] != 0x01) return false;  // CMD 不匹配
    out->x    = (int16_t)((frame[4] << 8) | frame[5]);
    out->y    = (int16_t)((frame[6] << 8) | frame[7]);
    out->flag = frame[8];
    return true;
}
```

### 6. I2C (传感器: MPU6050 / OLED)

```c
#define I2C_DEVICE  I2C0_BASE
#define OLED_ADDR   0x3C

void I2C_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_I2C0);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOB);
    while (!SysCtlPeripheralReady(SYSCTL_PERIPH_I2C0));

    GPIOPinConfigure(GPIO_PB2_I2C0SCL);
    GPIOPinConfigure(GPIO_PB3_I2C0SDA);
    GPIOPinTypeI2CSCL(GPIO_PORTB_BASE, GPIO_PIN_2);
    GPIOPinTypeI2C(GPIO_PORTB_BASE, GPIO_PIN_3);

    I2CMasterInitExpClk(I2C_DEVICE, SysCtlClockGet(), true); // 100kHz
}

bool I2C_Write(uint8_t devAddr, uint8_t regAddr,
               const uint8_t *data, uint32_t len) {
    I2CMasterSlaveAddrSet(I2C_DEVICE, devAddr, false);
    I2CMasterDataPut(I2C_DEVICE, regAddr);
    I2CMasterControl(I2C_DEVICE, I2C_MASTER_CMD_BURST_SEND_START);

    for (uint32_t i = 0; i < len; i++) {
        while (I2CMasterBusy(I2C_DEVICE));
        I2CMasterDataPut(I2C_DEVICE, data[i]);
        I2CMasterControl(I2C_DEVICE, (i == len - 1) ?
                         I2C_MASTER_CMD_BURST_SEND_FINISH :
                         I2C_MASTER_CMD_BURST_SEND_CONT);
    }
    while (I2CMasterBusy(I2C_DEVICE));
    return !I2CMasterErr(I2C_DEVICE);
}
```

## PID 控制算法 (电赛核心)

几乎所有电赛控制题都需要 PID。

```c
typedef struct {
    float Kp, Ki, Kd;        // 系数
    float setpoint;           // 目标值
    float integral;           // 积分累加
    float prev_error;         // 上次误差
    float out_min, out_max;   // 输出限幅
    float integral_limit;     // 积分限幅 (防积分饱和)
} PID_Controller;

void PID_Init(PID_Controller *pid, float Kp, float Ki, float Kd,
              float out_min, float out_max, float integral_limit) {
    pid->Kp = Kp;  pid->Ki = Ki;  pid->Kd = Kd;
    pid->integral = 0;
    pid->prev_error = 0;
    pid->out_min = out_min;
    pid->out_max = out_max;
    pid->integral_limit = integral_limit;
}

float PID_Compute(PID_Controller *pid, float setpoint, float measure,
                  float dt) {
    float error = setpoint - measure;

    // 积分项 (带限幅)
    pid->integral += error * dt;
    if (pid->integral >  pid->integral_limit) pid->integral =  pid->integral_limit;
    if (pid->integral < -pid->integral_limit) pid->integral = -pid->integral_limit;

    // 微分项 (测量值微分，避免微分突变)
    float derivative = -(measure - pid->prev_error) / dt;  // 注意符号
    pid->prev_error = measure;  // 保存本次测量值

    // 计算输出
    float output = pid->Kp * error
                 + pid->Ki * pid->integral
                 + pid->Kd * derivative;

    // 输出限幅
    if (output > pid->out_max) output = pid->out_max;
    if (output < pid->out_min) output = pid->out_min;

    return output;
}
```

### PID 调参经验

| 参数 | 作用 | 过大时 | 过小时 |
|------|------|--------|--------|
| Kp | 响应速度 | 超调、震荡 | 响应慢、静态误差大 |
| Ki | 消除稳态误差 | 积分饱和、震荡 | 稳态误差消除慢 |
| Kd | 抑制超调 | 放大噪声、抖动 | 超调大、震荡 |

**电赛快速调参法:**
1. Ki=0, Kd=0, 逐步增大 Kp 直到出现临界震荡
2. 取临界 Kp 的 0.6 倍
3. 加入 Ki=0.2*Kp, 逐渐增大直到稳态误差消除
4. 加入 Kd=0.1*Kp, 抑制超调

```c
// ---- 循迹 PID 使用示例 ----
PID_Controller line_pid;
PID_Init(&line_pid, 2.5f, 0.5f, 0.8f, -500.0f, 500.0f, 200.0f);

// 在主循环中:
void LineTracking_Loop(void) {
    static uint32_t last_time = 0;
    uint32_t now = g_sysTick;
    float dt = (now - last_time) / 1000.0f;
    last_time = now;

    if (uart_frame_ready) {
        VisionData vision;
        if (ParseVisionData(uart_rx_buf, uart_rx_idx, &vision)) {
            // vision.x 是实测偏差值, 目标 setpoint = 0 (居中)
            float correction = PID_Compute(&line_pid, 0, vision.x, dt);

            // 转换为左右轮差速
            float left_speed  = BASE_SPEED - correction;
            float right_speed = BASE_SPEED + correction;

            Motor_SetSpeeds(left_speed, right_speed);
        }
        uart_rx_idx = 0;
        uart_frame_ready = false;
    }
}
```

## 电机驱动 (TB6612 / L298N / DRV8833)

```c
// ---- 电机控制引脚 ----
#define MOTOR_L_IN1  GPIO_PIN_4   // PB4
#define MOTOR_L_IN2  GPIO_PIN_5   // PB5
#define MOTOR_R_IN1  GPIO_PIN_0   // PE0
#define MOTOR_R_IN2  GPIO_PIN_1   // PE1

void Motor_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOB);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOE);

    GPIOPinTypeGPIOOutput(GPIO_PORTB_BASE, MOTOR_L_IN1 | MOTOR_L_IN2);
    GPIOPinTypeGPIOOutput(GPIO_PORTE_BASE, MOTOR_R_IN1 | MOTOR_R_IN2);
}

// 左电机: speed > 0 正转, < 0 反转, -1000~1000
void MotorL_SetSpeed(int16_t speed) {
    if (speed > 0) {
        GPIOPinWrite(GPIO_PORTB_BASE, MOTOR_L_IN1, MOTOR_L_IN1);  // IN1=1
        GPIOPinWrite(GPIO_PORTB_BASE, MOTOR_L_IN2, 0);             // IN2=0
        PWM_SetDuty(PWM0_BASE, PWM_GEN_0, PWM_OUT_0, speed / 1000.0f);
    } else if (speed < 0) {
        GPIOPinWrite(GPIO_PORTB_BASE, MOTOR_L_IN1, 0);             // IN1=0
        GPIOPinWrite(GPIO_PORTB_BASE, MOTOR_L_IN2, MOTOR_L_IN2);  // IN2=1
        PWM_SetDuty(PWM0_BASE, PWM_GEN_0, PWM_OUT_0, -speed / 1000.0f);
    } else {
        GPIOPinWrite(GPIO_PORTB_BASE, MOTOR_L_IN1 | MOTOR_L_IN2, 0); // 刹车
        PWM_SetDuty(PWM0_BASE, PWM_GEN_0, PWM_OUT_0, 0);
    }
}
```

## 编码器测速 (正交编码/QEI)

```c
volatile int32_t encoder_left_count  = 0;
volatile int32_t encoder_right_count = 0;

void QEI_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_QEI0);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOF);

    // PF0=PhA, PF2=PhB (QEI0)
    GPIOPinConfigure(GPIO_PF0_PHA0);
    GPIOPinConfigure(GPIO_PF2_PHB0);
    GPIOPinTypeQEI(GPIO_PORTF_BASE, GPIO_PIN_0 | GPIO_PIN_2);

    QEIConfigure(QEI0_BASE, QEI_CONFIG_CAPTURE_A_B | QEI_CONFIG_NO_RESET |
                            QEI_CONFIG_QUADRATURE | QEI_CONFIG_NO_SWAP, 0);
    QEIVelocityConfigure(QEI0_BASE, QEI_VELDIV_1,
                         SysCtlClockGet() / 100);  // 速度采样周期
    QEIVelocityEnable(QEI0_BASE);
    QEIEnable(QEI0_BASE);
}

// 读取速度 (脉冲/秒)
int32_t QEI_GetVelocity(uint32_t base) {
    return QEIVelocityGet(base);
}
```

## 联调模板 (视觉模块 → TI MCU → 执行器)

完整的主循环模板:

```c
int main(void) {
    // ---- 初始化 ----
    SystemClockInit();
    IntMasterEnable();

    SysTick_Init();
    UART2_Init(115200);     // 接收 K230 视觉数据
    PWM_Init(20000);         // 电机 PWM 20kHz
    Motor_Init();
    ADC_Init();
    LED_Init();

    // PID 初始化
    PID_Controller line_pid, turn_pid;
    PID_Init(&line_pid, 2.5f, 0.5f, 0.8f, -500, 500, 200);
    PID_Init(&turn_pid, 3.0f, 0.1f, 1.0f, -300, 300, 100);

    uint32_t last_loop = 0;
    bool running = false;

    while (1) {
        uint32_t now = g_sysTick;
        float dt = (now - last_loop) / 1000.0f;
        last_loop = now;

        // ---- 1. 处理视觉数据 ----
        if (uart_frame_ready) {
            VisionData vision;
            if (ParseVisionData(uart_rx_buf, uart_rx_idx, &vision)) {
                if (!running) {
                    running = true;
                    LED_ON(LED_GREEN);
                }

                // 位置/姿态 PID
                float steer = PID_Compute(&line_pid, 0, vision.x, dt);
                float speed_adj = PID_Compute(&turn_pid, 0, vision.y, dt);

                MotorL_SetSpeed((int16_t)(BASE_SPEED + steer + speed_adj));
                MotorR_SetSpeed((int16_t)(BASE_SPEED - steer - speed_adj));
            }
            uart_rx_idx = 0;
            uart_frame_ready = false;
        }

        // ---- 2. 读取传感器 (每 10ms) ----
        static uint32_t last_sensor = 0;
        if (now - last_sensor > 10) {
            last_sensor = now;
            ADC_Sample();
            // adc_values[0] 红外传感器
            // adc_values[1] 电池电压
        }

        // ---- 3. 安全保护 ----
        // 超时无数据 → 停车
        if (running && (now - last_loop > 500)) {
            MotorL_SetSpeed(0);
            MotorR_SetSpeed(0);
            running = false;
            LED_ON(LED_RED);
        }
    }
}
```

## 电赛常见外设速查

| 外设 | 接口 | 典型芯片/型号 | 注意 |
|------|------|-------------|------|
| MPU6050 (六轴) | I2C | 0x68 | 上电需延时初始化 |
| OLED 显示屏 | I2C / SPI | SSD1306 0.78" | 0x3C 地址最常用 |
| 红外避障 | GPIO / ADC | TCRT5000 | 模拟量判断距离 |
| 超声波测距 | GPIO | HC-SR04 | Trig>10us, Echo脉宽 |
| 编码器电机 | GPIO+Timer | JGA25-370 | 注意 AB 相序 |
| 舵机 | PWM 50Hz | SG90 / MG996R | 周期必须 20ms |
| 蓝牙/WiFi | UART | HC-05 / ESP8266 | AT 指令配置 |

## 调试技巧

```c
// 1. 串口打印调试信息
#define DEBUG_UART  UART0_BASE
void DEBUG_Print(const char *fmt, ...) {
    char buf[128];
    // 简单实现: sprintf + UART 发送
}

// 2. LED 状态指示
// 绿灯闪烁 = 正常运行
// 红灯 = 错误/超时
// 蓝灯 = 数据接收中

// 3. 看门狗 (防止死机)
void Watchdog_Init(void) {
    SysCtlPeripheralEnable(SYSCTL_PERIPH_WDOG0);
    WatchdogReloadSet(WDOG0_BASE, SysCtlClockGet());  // 1秒
    WatchdogEnable(WDOG0_BASE);
}
// 在主循环中定期喂狗:
// WatchdogReloadSet(WDOG0_BASE, SysCtlClockGet());

// 4. 记录运行数据 (通过串口回传)
typedef struct {
    uint32_t timestamp;
    float setpoint, measure, output;
} LogEntry;
```
