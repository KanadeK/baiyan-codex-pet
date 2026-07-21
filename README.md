# 白砚 / Baiyan Codex Pet

<p align="center">
  <img src="media/showcase.gif" alt="白砚的九种 Codex 状态动画" width="240">
</p>

<p align="center">白砚是一只白发猫耳、黑色「41」连帽衫的原创 Codex Desktop 桌面宠物。</p>

<p align="center">
  <a href="https://kanadek.github.io/baiyan-codex-pet/">动画预览</a> |
  <a href="https://learn.chatgpt.com/docs/pets">Codex Pets 官方说明</a> |
  <a href="NOTICE.md">来源与许可</a>
</p>

## 安装

[在 Codex 中安装白砚](codex://pets/install?name=%E7%99%BD%E7%A0%9A%20%2F%20Baiyan&imageUrl=https%3A%2F%2Fraw.githubusercontent.com%2FKanadeK%2Fbaiyan-codex-pet%2Fmain%2Fpet%2Fspritesheet.webp&spriteVersionNumber=2)

如果浏览器没有打开 `codex://`，可运行：

```powershell
irm https://raw.githubusercontent.com/KanadeK/baiyan-codex-pet/main/scripts/install.ps1 | iex
```

```bash
curl -fsSL https://raw.githubusercontent.com/KanadeK/baiyan-codex-pet/main/scripts/install.sh | sh
```

安装器会校验 SHA-256，并在已有同 ID 宠物时备份旧版本。也可把 `pet/pet.json` 和 `pet/spritesheet.webp` 放到 `~/.codex/pets/baiyan-vesper/`，在 **Settings > Pets** 中刷新后选择白砚。

## 九种动作

| Codex 状态 | 动作 |
| --- | --- |
| 空闲陪伴 | 轻微呼吸 |
| 向右/向左移动 | 奔跑与镜像 |
| 唤醒 | 挥手问候 |
| 任务完成 | 开心跳跃 |
| 任务受阻 | 小幅摇晃 |
| 等待回复 | 安静等候 |
| 工作中 | 使用小笔记本 |
| 等待验收 | 呈上结果 |

## 格式与验证

- 图集：`1536 × 1872` lossless WebP；网格：`8 × 9`；单格：`192 × 208`
- 透明 RGBA、`spriteVersionNumber: 2`、小于官方 20 MiB 限制
- 验证器逐格检查尺寸、透明度、已用帧、空白帧、格式和元数据

```powershell
uv venv .venv
uv pip install --python .venv\Scripts\python.exe -r requirements-dev.txt
.venv\Scripts\python.exe scripts\build_assets.py
.venv\Scripts\python.exe scripts\validate_pet.py
.venv\Scripts\python.exe -m pytest -q
```

## 素材与权利

- 白砚的参考设定由项目委托方提供，并已授权用于本项目。
- 仓库不分发原始参考图；其中的姿势板是以该设定为视觉参考、由 OpenAI 内置图像生成工具创作的新图。
- 本地处理移除了统一色键背景；图集、动效预览与校验和均由仓库脚本确定性生成。
- 构建、校验和安装器基础由维护者此前的 MIT 许可宠物项目适配而来；本仓库拥有独立 Git 历史。
- 完整生成提示见 [artwork/PROMPT.md](artwork/PROMPT.md)，权利边界见 [NOTICE.md](NOTICE.md)。

## License

代码、文档和本仓库原创宠物素材采用 [MIT License](LICENSE) 发布；详见 [NOTICE.md](NOTICE.md)。
