# 一、环境配置
我们推荐使用conda进行环境的创建，首先建立一个python11的虚拟环境：
```bash
conda create --name rag_llm python=3.11
conda activate rag_llm
```

接下来，下载本项目到本地：
```bash
git clone https://github.com/Aye10032/AcademyKnowledgeBot
cd AcademyKnowledgeBot
```

## 1、安装torch
首先，手动安装CUDA版本的torch，在此之前，请先确认你的计算机上[安装了相应版本的CUDA](https://docs.nvidia.com/cuda/)

若cuda版本为11.8：
```bash
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

若cuda版本为11.8：
```bash
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```
理论上安装最新版即可，若出现兼容问题，本项目开发使用的版本为torch2.2.0

## 2、安装其它依赖
```bash
pip install -r requirements.txt
```
注意，本项目使用的pandas版本为pandas 2.0，langchain为langchain 0.1，因此请务必建立新的环境进行运行，否则可能会造成您现有的旧版本代码无法运行。

# 二、修改配置文件
首先，请将根目录下的`config.example.yml`复制到`config.yml`作为您自己的配置文件

