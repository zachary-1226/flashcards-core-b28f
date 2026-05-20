# flashcards-core-b28f

一个基于 Django + jQuery 构建的轻量级本地学习闪卡系统，旨在帮助您高效记录、整理和背诵各类知识要点。

## 如何运行

### 1. 安装项目依赖
在项目根目录下运行以下命令安装必要的依赖包：
```bash
pip install -r requirements.txt
```

### 2. 执行数据库迁移
```bash
python card_manager.py migrate
```

### 3. 启动本地服务
启动本地 Django 开发服务器：
```bash
python card_manager.py runserver
```

启动后，在浏览器中访问 `http://127.0.0.1:8000` 即可开始使用。
