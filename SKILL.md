---
name: comfyui-launcher
description: 启动ComfyUI并配置Windows模型共享。用于：(1)启动ComfyUI生图服务 (2)配置WSL2到Windows的模型目录软链接 (3)重启ComfyUI使custom_nodes生效
---

# ComfyUI Launcher

## 启动ComfyUI

```bash
cd ~/.openclaw/workspace/comfyui && .venv/bin/python main.py --listen 0.0.0.0 --port 8188
```

- `--listen 0.0.0.0` - 允许Windows浏览器访问
- `--port 8188` - 默认端口

## 访问地址

从Windows浏览器打开：`http://<WSL2-IP>:8188`

获取WSL2 IP：
```bash
hostname -I | awk '{print $1}'
```

## 模型软链接（一次性设置）

```bash
# 创建models目录
mkdir -p ~/.openclaw/workspace/comfyui/models

# 链接各子目录
cd ~/.openclaw/workspace/comfyui/models
ln -sf "/mnt/f/comfyui v8/models/checkpoints" checkpoints
ln -sf "/mnt/f/comfyui v8/models/loras" loras
ln -sf "/mnt/f/comfyui v8/models/vae" vae
ln -sf "/mnt/f/comfyui v8/models/clip" clip
ln -sf "/mnt/f/comfyui v8/models/controlnet" controlnet
ln -sf "/mnt/f/comfyui v8/models/upscale_models" upscale_models
ln -sf "/mnt/f/comfyui v8/models/embeddings" embeddings
ln -sf "/mnt/f/comfyui v8/models/ipadapter" ipadapter
# 更多目录同理...
```

软链接持久有效，重启WSL后依然可用。

## 重启ComfyUI

```bash
# 停止
pkill -f "python.*main.py" || true

# 启动
cd ~/.openclaw/workspace/comfyui && .venv/bin/python main.py --listen 0.0.0.0 --port 8188
```