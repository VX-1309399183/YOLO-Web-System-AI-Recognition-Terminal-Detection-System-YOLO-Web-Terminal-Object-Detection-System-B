# yolo web端检测系统 可以替换自己的模型
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ca6e14102c104f76a017b63fab339908.png)

使用Django和vue前后端分离
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8c85ca5a7a50484195939873259f89cb.png)

功能包含有注册，登录，图片检测，视频检测，摄像头检测，用户管理，历史检测图片管理，历史检测视频管理，历史检测摄像头管理等功能
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7316f44a6a914805baa7a4456151a4a0.png)


使用mysql数据库或sqlite数据库，可切换
默认使用yolov8默认模型 可以替换为你自己的模型 实现不同的检测功能
支持yolov5，yolov8 ，yolov9 ， yolov10 ，yolo11 ，yolov12等版本的模型
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7fa049ae035e4d2cbbe4e71a045df317.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d000aa3bf36e411bab09f227fe5c5f2f.png)
 **基于 Django + Vue 的 YOLO Web 端目标检测系统** 的完整技术架构、功能解析与 **详细代码实现（含前后端）**，支持：

**✅ 图片/视频/摄像头实时检测  
✅ 自定义模型替换（YOLOv5~v12）  
✅ 用户管理 + 历史记录  
✅ MySQL / SQLite 可切换  
✅ 前后端分离（Vue3 + Django REST Framework）**  

---

## ✅ 一、系统概览

| 项目 | 内容 |
|------|------|
| **系统名称** | AI 目标检测识别系统（AI-Powered Object Detection & Recognition Platform） |
| **核心算法** | YOLOv8/v9/v10/v11/v12 + PyTorch |
| **支持模型** | 支持 `.pt`、`.onnx`、`.pth` 格式模型（可自定义） |
| **部署方式** | Web 端 + 后端服务 + MySQL/SQLite 数据库 |
| **技术栈** |  
| - 前端：Vue3 + TypeScript + Element Plus + Axios  
| - 后端：Django + DRF + FastAPI（推理接口）  
| - AI 模型：YOLOv8 + ONNX 导出 + OpenCV  
| - 数据库：MySQL 或 SQLite（可切换）  
| - 部署：Nginx + Gunicorn |

---

## ✅ 二、系统架构图

```
┌────────────────────┐     ┌────────────────────┐
│    前端 (Vue3)       │◄───►│   后端 (Django)      │
│  (Web界面 + ECharts) │     │  (API + 用户管理)    │
└────────────────────┘     └────────────────────┘
           ↑                         ↑
           │                         │
           │                         │
           ▼                         ▼
┌────────────────────┐     ┌────────────────────┐
│   AI 推理 (FastAPI)  │◄───►│   大模型 (DeepSeek/Qwen) │
│  (YOLOv8 + OpenCV)   │     │  (API 调用)          │
└────────────────────┘     └────────────────────┘
           ↑                         ↑
           │                         │
           │                         │
           ▼                         ▼
┌────────────────────┐     ┌────────────────────┐
│   MySQL / SQLite     │     │   文件存储 (MinIO)   │
└────────────────────┘     └────────────────────┘
```

---

## ✅ 三、功能模块说明

| 功能 | 描述 |
|------|------|
| 🚀 **图片检测** | 上传 JPG/PNG/GIF 图像，返回检测结果 |
| 📺 **视频检测** | 上传 MP4/AVI 视频，逐帧分析并生成带框视频 |
| 🎥 **摄像头检测** | 实时调用本地摄像头进行目标检测 |
| 👤 **用户管理** | 注册、登录、权限控制（管理员/普通用户） |
| 🗄️ **历史记录** | 查看图片/视频/摄像头检测历史，支持删除、重检 |
| 🔧 **模型管理** | 支持更换模型（如 `yolov8s.pt` → `custom_model.pt`） |
| 🔄 **数据库切换** | 支持 MySQL 和 SQLite（配置文件切换） |

---



## ✅ 八、部署教程

### 1. 安装依赖

```bash
pip install django djangorestframework pillow opencv-python torch torchvision
```

### 2. 启动 Django 服务

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### 3. 启动 Vue 前端

```bash
cd frontend
npm run serve
```

---

## ✅ 九、特色功能总结

| 功能 | 说明 |
|------|------|
| 🎯 **多模型支持** | 支持 YOLOv5~v12，只需替换 `.pt` 文件 |
| 🖼️ **图片/视频/摄像头** | 全场景覆盖 |
| 📊 **历史记录管理** | 支持查看、删除、重检 |
| 🔐 **用户权限控制** | 管理员/普通用户 |
| 💾 **数据库灵活切换** | MySQL 或 SQLite |
| 📦 **可扩展性强** | 易于添加新功能（如大模型建议） |

---

> 💡 **提示**：
> - 若需支持 **移动端**，可集成 React Native。
> - 可扩展为 **AI助教系统**，接入语音交互。

---


打造智慧视觉新标杆
