# 灵感日历 (Linggan Calendar)

一个基于 uni-app 和 uniCloud 的云端一体化日历应用系统。

## 📋 项目简介

灵感日历是一个完整的日历应用解决方案，包含前端应用和后台管理系统：

- **uni-starter-app** - 基于 uni-app 的前端应用，支持多端发布（H5、小程序、App）
- **uni-admin-backend** - 基于 uni-admin 的后台管理系统

## 🏗️ 项目结构

```
new_linggan-calendar/
├── uni-starter-app/        # 前端应用
│   ├── pages/             # 页面文件
│   ├── components/        # 组件
│   ├── uniCloud-aliyun/   # uniCloud云函数
│   ├── package.json       # 项目依赖
│   └── README.md          # 前端应用说明
├── uni-admin-backend/      # 后台管理系统
│   ├── pages/             # 后台页面
│   ├── components/        # 后台组件
│   ├── uniCloud-aliyun/   # 后台云函数
│   ├── package.json       # 项目依赖
│   └── README.md          # 后台系统说明
├── LICENSE                # 开源协议
└── README.md              # 项目说明文档（本文件）
```

## 🔧 环境要求

### 必需工具

1. **HBuilderX** (推荐版本 3.2.6+)
   - 下载地址：[https://www.dcloud.io/hbuilderx.html](https://www.dcloud.io/hbuilderx.html)
   - 建议下载标准版或App开发版

2. **Node.js** (推荐版本 14.x 或更高)
   - 下载地址：[https://nodejs.org/](https://nodejs.org/)

3. **uniCloud 账号**
   - 注册地址：[https://unicloud.dcloud.net.cn/](https://unicloud.dcloud.net.cn/)
   - 需要创建服务空间用于部署云函数和云数据库

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/470503790/new_linggan-calendar.git
cd new_linggan-calendar
```

### 2. 前端应用（uni-starter-app）配置

#### 2.1 使用 HBuilderX 打开项目

1. 打开 HBuilderX
2. 点击 `文件` -> `打开目录`
3. 选择 `uni-starter-app` 文件夹

#### 2.2 安装依赖

在 HBuilderX 内置终端或项目根目录下运行：

```bash
cd uni-starter-app
npm install
```

#### 2.3 配置 uniCloud

1. 右键点击 `uniCloud-aliyun` 目录
2. 选择 `关联云服务空间或项目`
3. 登录你的 DCloud 账号
4. 选择或创建一个服务空间

#### 2.4 初始化云数据库

1. 右键点击 `uniCloud-aliyun/database` 目录
2. 选择 `上传所有DB Schema及扩展校验函数`
3. 等待上传完成

#### 2.5 上传云函数

1. 右键点击 `uniCloud-aliyun/cloudfunctions` 目录
2. 选择 `上传所有云函数及公共模块`
3. 等待上传完成

#### 2.6 运行项目

- **运行到浏览器（H5）**：点击 HBuilderX 工具栏的 `运行` -> `运行到浏览器` -> 选择浏览器
- **运行到微信小程序**：点击 `运行` -> `运行到小程序模拟器` -> `微信开发者工具`
- **运行到 App**：点击 `运行` -> `运行到手机或模拟器`

### 3. 后台管理系统（uni-admin-backend）配置

#### 3.1 使用 HBuilderX 打开项目

1. 打开 HBuilderX
2. 点击 `文件` -> `打开目录`
3. 选择 `uni-admin-backend` 文件夹

#### 3.2 配置 uniCloud

1. 右键点击 `uniCloud-aliyun` 目录
2. 选择 `关联云服务空间或项目`
3. 选择与前端应用相同的服务空间（确保数据共享）

#### 3.3 上传云端资源

1. 上传数据库 Schema（如果前端已上传可跳过）
2. 上传云函数和公共模块

#### 3.4 运行后台

```bash
# 在 uni-admin-backend 目录下
npm install
```

然后在 HBuilderX 中运行到浏览器：
- 点击 `运行` -> `运行到浏览器` -> 选择浏览器

#### 3.5 登录后台

1. 首次使用需要创建管理员账号
2. 访问后台登录页面，按照提示完成注册或登录
3. 登录后即可管理日历数据

## 📖 详细文档

### uni-starter-app 文档

- [uni-starter 官方文档](https://uniapp.dcloud.io/uniCloud/uni-starter.html)
- [uni-app 官方文档](https://uniapp.dcloud.io/)
- [uniCloud 官方文档](https://uniapp.dcloud.io/uniCloud/)

### uni-admin-backend 文档

- [uni-admin 官方文档](https://uniapp.dcloud.io/uniCloud/admin.html)
- [uni-admin 演示站点](http://hellouniadmin.dcloud.net.cn/admin/)
- [uni-admin 视频教程](https://www.bilibili.com/video/BV17p4y1a71x?p=13)

## 🛠️ 开发指南

### 目录结构说明

#### 前端应用目录

- `pages/` - 应用页面
- `components/` - 公共组件
- `static/` - 静态资源（图片、字体等）
- `uniCloud-aliyun/` - 云端代码
  - `cloudfunctions/` - 云函数
  - `database/` - 数据库 Schema

#### 后台管理目录

- `pages/` - 管理页面
- `components/` - 后台组件
- `js_sdk/` - JavaScript SDK
- `uniCloud-aliyun/` - 后台云函数

### 常用命令

```bash
# 安装依赖
npm install

# 清理缓存（如遇到问题）
npm cache clean --force
```

## 🔍 常见问题

### Q: HBuilderX 无法关联云服务空间？
A: 请确保已登录 DCloud 账号，并且账号下已创建 uniCloud 服务空间。

### Q: 云函数上传失败？
A: 检查网络连接，确保已正确关联服务空间，必要时重启 HBuilderX。

### Q: 小程序运行报错？
A: 确保已安装对应的小程序开发者工具，并在 HBuilderX 中配置了正确的路径。

### Q: 前端和后台如何共享数据？
A: 确保前端应用和后台管理系统关联到同一个 uniCloud 服务空间。

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request 来帮助改进项目！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 📄 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。

## 📞 联系方式

如有问题或建议，欢迎通过以下方式联系：

- 提交 [Issue](https://github.com/470503790/new_linggan-calendar/issues)
- 访问 [DCloud 社区](https://ask.dcloud.net.cn/)

## 🙏 致谢

本项目基于以下优秀的开源项目：

- [uni-app](https://uniapp.dcloud.io/) - 跨平台应用开发框架
- [uniCloud](https://unicloud.dcloud.net.cn/) - serverless 云开发平台
- [uni-starter](https://ext.dcloud.net.cn/plugin?id=5057) - uni-app 项目模板
- [uni-admin](https://ext.dcloud.net.cn/plugin?id=3268) - 后台管理框架

---

💡 **提示**：初次使用建议先阅读 [uni-app 官方文档](https://uniapp.dcloud.io/) 了解基础概念。
