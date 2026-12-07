# Muse Studio · 本地 AI 音乐工坊（客户端入口）

把 **YuE2**（开源音乐生成模型）包成一个能双击运行的 Windows 桌面应用：写风格 / 写歌词 → 本地生成 → 作品库 → 播放 / 导出 mp3。全程本地跑，不联网、不上传、不要 API Key。

<p align="center">
  <img src="screenshots/create.png" width="49%" alt="创作页" />
  <img src="screenshots/library.png" width="49%" alt="作品库" />
</p>

<!-- closed-source release page -->
> [!IMPORTANT]
> **本仓库是闭源（专有）软件的发布与下载页**，仅包含 README、许可协议与下载页（index.html），**不提供源代码，也不在任何公开渠道提供源码**。
> 仅许可免费下载与使用；禁止复制、修改、再分发及商业使用。条款见 [LICENSE](LICENSE)。

## 下载

最新版本 **v1.2.0**（2026-12-06）· [全部历史版本](https://github.com/1752370874-blip/MuseStudio/releases)

| 文件 | 大小 | 下载 |
| :-- | --: | :-- |
| `MuseStudio-1.2.0-portable.exe` | 70.9 MB | [下载](https://github.com/1752370874-blip/MuseStudio/releases/download/v1.2.0/MuseStudio-1.2.0-portable.exe) |

<sub>下载页：<https://1752370874-blip.github.io/MuseStudio/></sub>

---
## 声明：我只写了客户端入口

这个项目里有两种东西，请分清楚：

| | 谁做的 | 说明 |
|---|---|---|
| **客户端**（Electron 外壳、界面、本地进程编排、参考曲分析、转谱接线、打包） | **我** | 客户端整体由我独立实现，随安装包分发，现为闭源专有 |
| **音乐模型** `YuE2-3B`、`YuE2-Vae`、`MERT-v2-FullSong`、`SheetSage2` 权重 | **不是我** | 原作者的模型，我**只是下载到自己机器上用**；本项目不分发权重，需自行从上游获取 |
| **推理代码** `YuE` 仓库 | **不是我** | 上游 `multimodal-art-projection/YuE`，模型加载、推理、`cot` 条件生成全部来自上游 |

**所以：**

- ❌ 我没有训练、微调、蒸馏任何模型；不声称对模型权重或推理算法有任何原创贡献。
- ❌ 这个项目**不是**"我开发了一个 AI 音乐模型"，只是"我给一个开源模型做了个能用的客户端入口"。
- ✅ 我做的事情是：Electron 壳 + 界面 + 把 Python 推理进程接起来 + 进度解析 + 作品库/播放器/导出 + 参考曲风格分析 + 照旋律翻唱的流程串接 + portable exe 打包。
- ✅ 模型权重的全部权利属于原作者，按其原许可证（**CC BY-NC 4.0，禁止商用**）使用，见 [THIRD-PARTY.md](THIRD-PARTY.md)。

如果你要引用模型能力，请引用上游项目和论文，不要引用这个仓库。

---


## 上游来源

| 组件 | 上游 | 许可证 |
|---|---|---|
| `YuE2-3B` 权重 | [huggingface.co/m-a-p/YuE2-3B](https://huggingface.co/m-a-p/YuE2-3B) · [项目页](https://map-yue2.github.io/) | CC BY-NC 4.0 |
| `YuE2-Vae` 权重 | [huggingface.co/m-a-p/YuE2-Vae](https://huggingface.co/m-a-p/YuE2-Vae) | CC BY-NC 4.0 |
| `MERT-v2-FullSong` 权重 | [huggingface.co/m-a-p/MERT-v2-FullSong](https://huggingface.co/m-a-p/MERT-v2-FullSong) | CC BY-NC 4.0 |
| `SheetSage2` 权重 + 代码 | [huggingface.co/m-a-p/SheetSage2](https://huggingface.co/m-a-p/SheetSage2) | CC BY-NC 4.0 |
| `YuE` 推理代码 | [github.com/multimodal-art-projection/YuE](https://github.com/multimodal-art-projection/YuE) | Apache-2.0（代码）/ 模型另有许可 |

**禁止商用**：这些权重是 CC BY-NC 4.0（NonCommercial）。个人玩、学习、研究可以；拿去做商业产品、付费服务、广告变现不行。

---


## 功能

- **创作**：风格描述（自由输入 + 7 个预设）、中英文歌词、纯音乐开关、时长上限（4500 / 6000 / 7500 / 9000 token）、seed
- **参考歌曲 → 模仿曲风**：拖入一首 mp3/wav/flac/m4a，本地分析 BPM、调性（推测）、亮度、鼓密度、人声位置、低频厚度，自动生成"像它"的中英文风格描述追加到提示词；出歌后能对比「参考曲 vs 新歌 BPM」，作品卡片带「参考」标签
  - 内置参考曲风格分析（纯 numpy，不占显卡）
  - 给出 **4 个候选方向**（忠实近似 / 更带劲 / 更温柔 / 器乐版），点一下切换
- **照旋律翻唱**：参考曲先用 **SheetSage2** 转成旋律 ABC → 再用「原曲旋律 + 你写的新歌词 + 新风格」重唱（`cot=melody`）。这是旋律条件重唱，不是扒音轨/去人声，转谱本身会有错音
- **生成**：8G 低显存参数（`--low-vram --budget 8 --quantization fp8` + `expandable_segments`），单任务队列，实时进度（token / tokens/s / 阶段 / 秒表）
- **多版本挑选（best-of-N）**：同一提示词跑 1 / 3 / 5 次（seed 递推），出完边听边留一版
- **纯音乐**：内置三段式生成流程（写谱 → 搬声部 → 重渲染），自动压上限、OOM 降档重试
- **作品库 / 播放器 / 详情 / 设置**：搜索、筛选、封面、改名、收藏、删除、导出 mp3；底部播放条、进度拖动、音量、循环、上下首；快捷 `Space` / `←→` / `Esc`

<p align="center">
  <img src="screenshots/ref-panel.png" width="49%" alt="参考曲分析" />
  <img src="screenshots/detail.png" width="49%" alt="作品详情" />
</p>

---

---

## 许可

专有软件许可协议（EULA）：**仅许可免费下载与使用**，禁止复制、修改、再分发及商业使用。完整条款见 [LICENSE](LICENSE)。

© 2026 1752370874-blip（岁月在天河）。保留所有权利。
