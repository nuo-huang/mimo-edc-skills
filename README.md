# MiMoCode 电子设计竞赛 Skills

全国大学生电子设计竞赛 (NUEDC) 常用开发 skill 集合，可直接安装到 MiMoCode (Codex) 中使用。

## Skills 列表

| Skill | 说明 | 适用场景 |
|-------|------|----------|
| [k230-canmv](skills/k230-canmv/) | K230 CANMV 视觉模块开发 | 颜色追踪、循线、AI 识别、AprilTag、二维码 |
| [openmv](skills/openmv/) | OpenMV 视觉模块开发 | 颜色追踪、循线、AprilTag、模板匹配、舵机控制 |
| [ti-mcu](skills/ti-mcu/) | TI 单片机嵌入式开发 | TM4C123 / C2000 / MSP430 外设驱动、PID 控制、电机驱动 |

## 安装方式

```bash
# 安装单个 skill
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo nuo-huang/mimo-edc-skills --path skills/k230-canmv

python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo nuo-huang/mimo-edc-skills --path skills/ti-mcu

# 一键安装全部
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo nuo-huang/mimo-edc-skills --path skills/k230-canmv skills/openmv skills/ti-mcu
```
