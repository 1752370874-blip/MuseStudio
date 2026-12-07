# 第三方组件与许可证（THIRD-PARTY NOTICES）

本仓库作者（客户端部分）**不拥有**下列模型权重与上游推理代码。它们按原许可证分发，
在此依法做归属声明（CC BY-NC 4.0 要求保留署名与非商业限制）。

## 1. YuE2-3B 权重

- 来源：https://huggingface.co/m-a-p/YuE2-3B
- 项目主页：https://map-yue2.github.io/
- 文件：`model.safetensors`（7,261,441,640 B，sha256 `1d55c42c1a9875c34f5d736e15078449992b044e807ce2a138e6cf289a1e59e9`）
- 许可证：**Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**
  https://creativecommons.org/licenses/by-nc/4.0/
- 权利归属：YuE2 作者团队（multimodal-art-projection / m-a-p）
- 本仓库的分发方式：**不随仓库分发权重**，只提供 sha256 校验值与下载脚本（`scripts/download-models.ps1`）

## 2. YuE2-Vae 权重

- 来源：https://huggingface.co/m-a-p/YuE2-Vae
- 文件：`model.safetensors`（530,512,720 B，sha256 `807ce9d5149fa27c5ad3e6582058469852e908f6c5acc8c8aa338e7ab7751346`）
- 许可证：CC BY-NC 4.0
- 权利归属：YuE2 作者团队

## 3. MERT-v2-FullSong 权重

- 来源：https://huggingface.co/m-a-p/MERT-v2-FullSong
- 文件：`model.safetensors`（2,529,812,848 B，sha256 `e6dd2ab187d6dd62b6521cd7d8f932e237acf0c5757745a7232082e28391350d`）
- 许可证：CC BY-NC 4.0（`license: cc-by-nc-4.0`）
- 权利归属：MERT / YuE2 作者团队
- 说明：SheetSage2 的骨干网络（backbone），照旋律翻唱时需要

## 4. SheetSage2 权重与推理代码

- 来源：https://huggingface.co/m-a-p/SheetSage2
- 文件：`model.safetensors`（228,738,564 B，sha256 `b235f68091a5f5b644000f2b5acb57d1e70432aca2b34ab1b9cf27236e1f4274`）+ `*.py` 推理/记谱代码
- 许可证：CC BY-NC 4.0（权重与随附代码，以随附 README 头部 `license:` 字段为准）
- 权利归属：SheetSage2 作者团队
- 说明：`models/kit/SheetSage2/` 下的 `.py`/`config.json` 等小文件是从上游仓库**逐字复制**的，
  未做修改（除上游作者自己发布时的内容）；本仓库作者不主张其版权

## 5. YuE 推理代码（未包含在本仓库，需自行 clone）

- 来源：https://github.com/multimodal-art-projection/YuE
- 许可证：Apache-2.0（代码）；模型权重另有许可，见该仓库 `MODEL_LICENSE`
- 用途：本客户端通过调用其 `yue2.exe` / Python API 完成生成，**没有**内置或改写其推理实现

## 6. 其他

- `qwen.tiktoken`（YuE2-3B）：随上游权重分发，属上游及其上游许可
- `licenses/SnakeBeta-NVIDIA-MIT.txt`、`licenses/stable-audio-tools-MIT.txt`：上游已附的第三方 MIT 声明，原样保留
- Electron / electron-builder：MIT（只在构建期与运行时使用，不随仓库分发源码）

## 商业使用提示

CC BY-NC 4.0 的 **NC** 条款禁止商业性使用。以下场景需要先获得原作者授权：

- 把模型或本客户端用于付费产品、付费服务、订阅/打赏变现
- 在企业内部生产流程中使用（视具体情形可能构成商业性使用）
- 用模型生成的内容做商业发行（生成的音乐本身也建议先做法律确认）

本仓库作者仅提供客户端，**不发布、不再分发模型权重**，不为上述使用承担责任。
如需商用，请联系各上游项目作者，或改用可商用的模型。
