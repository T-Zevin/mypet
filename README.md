# 🎅 Santa Scholar Codex Pet

一个戴着圣诞帽、眼镜和正装的像素风 Codex 桌面宠物。它会安静陪伴、奔跑、挥手、跳跃、等待、思考，也会在任务失败时露出沮丧的表情。

[English](README.en.md)

<p align="center">
  <img src="assets/preview.gif" alt="Santa Scholar 动画预览" width="288">
</p>

## ✨ 特点

- 紧凑清晰的像素风角色设计
- 9 种 Codex 动画状态
- 透明背景 WebP 精灵图
- 可直接放入 Codex 自定义宠物目录
- 已通过图集尺寸、透明度、帧数及空白单元格校验

## 📦 安装

### 方法一：下载 ZIP

1. 点击 GitHub 页面右上方的 **Code → Download ZIP**。
2. 解压下载的文件。
3. 在 `~/.codex/pets/` 下新建 `santa-scholar` 文件夹。
4. 将 `pet.json` 和 `spritesheet.webp` 复制进去。
5. 重新打开 Codex，在外观设置中选择 **Santa Scholar**，或使用 `/pet` 唤醒桌宠。

安装完成后的目录结构：

```text
~/.codex/pets/santa-scholar/
├── pet.json
└── spritesheet.webp
```

### 方法二：使用 Git

```bash
git clone https://github.com/T-Zevin/Santa-Scholar-Codex-Pet.git
mkdir -p ~/.codex/pets/santa-scholar
cp Santa-Scholar-Codex-Pet/pet.json Santa-Scholar-Codex-Pet/spritesheet.webp ~/.codex/pets/santa-scholar/
```

## 🎬 动画状态

| 状态 | 用途 |
|---|---|
| `idle` | 日常待机与眨眼 |
| `running-right` | 向右奔跑 |
| `running-left` | 向左奔跑 |
| `waving` | 挥手问候 |
| `jumping` | 跳跃庆祝 |
| `failed` | 任务失败或出错 |
| `waiting` | 等待任务 |
| `running` | 正在执行任务 |
| `review` | 检查或审阅结果 |

完整帧表：

![Santa Scholar 完整动画帧表](assets/contact-sheet.png)

## 🔧 技术规格

- 图集格式：WebP（RGBA 透明通道）
- 图集尺寸：`1536 × 1872`
- 单元格尺寸：`192 × 208`
- 图集布局：`8 × 9`
- 校验结果：0 个错误，0 个警告

## 📁 文件说明

```text
Santa-Scholar-Codex-Pet/
├── pet.json                 # 宠物名称、描述和精灵图路径
├── spritesheet.webp         # Codex 使用的完整动画图集
├── assets/
│   ├── preview.gif          # README 动画预览
│   ├── contact-sheet.png    # 九种状态的帧表
│   └── validation.json      # 自动校验结果
├── README.md
├── README.en.md
└── LICENSE
```

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源。

Copyright (c) 2026 T-Zevin

