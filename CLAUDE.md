# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个基于 **uni-app** 框架开发的**物流小程序**，使用 **Vue 3** 语法，支持多端发布（微信小程序、H5、App 等）。项目集成了 **uni-id-pages** 用户中心系统，提供完整的用户认证和管理功能。

### 核心功能模块
- **首页 (Home)**: 物流服务入口、合作伙伴展示、业务类型切换
- **运单 (Orders)**: 运单管理与状态跟踪
- **物流链 (Chain)**: 物流信息流展示
- **消息 (Message)**: 系统通知与消息
- **我的 (Mine)**: 用户中心、钱包、推广、服务管理

## 技术栈

### 前端
- **框架**: uni-app (Vue 3)
- **UI 组件库**: uni-ui (uni-icons, uni-forms, uni-list 等)
- **样式预处理**: SCSS
- **状态管理**: Vue 3 Composition API / Options API

### 云端
- **云开发**: UniCloud (阿里云/腾讯云)
- **用户认证**: uni-id-pages (支持微信登录、短信验证码、密码登录、Apple登录、支付宝登录等)
- **云函数**: uni-id-co (用户中心云对象)

## 项目结构

```
物流小程序/
├── pages/                      # 页面目录
│   ├── index/                  # 首页
│   ├── orders/                 # 运单页
│   ├── chain/                  # 物流链页
│   ├── message/                # 消息页
│   ├── mine/                   # 我的页
│   └── wallet/                 # 钱包相关
├── uni_modules/                # uni-app 模块
│   ├── uni-id-pages/           # 用户中心模块（核心）
│   │   ├── pages/              # 用户中心页面（登录、注册、个人资料等）
│   │   ├── uniCloud/cloudfunctions/uni-id-co/  # 云函数
│   │   └── config.js           # 客户端配置
│   ├── uni-captcha/            # 验证码
│   ├── uni-config-center/      # 配置中心
│   ├── uni-open-bridge-common/ # 开放平台桥接
│   └── ... (其他 UI 组件)
├── uniCloud-aliyun/            # UniCloud 阿里云配置
│   ├── cloudfunctions/         # 云函数目录
│   └── database/               # 数据库 schema
├── static/                     # 静态资源
│   ├── tabbar/                 # TabBar 图标
│   ├── home/                   # 首页资源
│   └── images/                 # 通用图片
├── components/                 # 自定义组件
├── App.vue                     # 应用入口
├── main.js                     # JS 入口
├── pages.json                  # 页面路由配置
├── manifest.json               # 应用配置
├── uni.scss                    # 全局样式变量
└── package.json                # 项目依赖
```

## 核心配置文件

### pages.json
- **TabBar 配置**: 5 个主Tab（首页、运单、物流链、消息、我的）
- **uniIdRouter**: 用户认证路由配置
  - 登录页: `uni_modules/uni-id-pages/pages/login/login-withoutpwd`
  - 需登录页面: `pages/index/index`, `uni_modules/uni-id-pages/pages/userinfo/userinfo`

### manifest.json
- **AppID**: `__UNI__752C804`
- **微信小程序 AppID**: `wx4c25c13842c07fb5`
- **Vue 版本**: Vue 3
- **H5 配置**: 端口 8080

### uni-id-pages/config.js
客户端登录方式配置，需与云端配置一致。

## 开发工作流

### 运行与构建

**使用 HBuilderX (推荐)**
1. 在 HBuilderX 中打开项目
2. 运行 → 运行到小程序模拟器 → 微信开发者工具
3. 或运行 → 运行到浏览器 → Chrome

**使用 CLI**
```bash
# 安装依赖
npm install

# 运行微信小程序
npm run dev:mp-weixin

# 运行 H5
npm run dev:h5

# 构建生产包
npm run build:mp-weixin
```

### 调试与测试

**前端调试**
- 使用 HBuilderX 的内置调试工具
- 微信开发者工具查看小程序运行效果
- 浏览器开发者工具调试 H5 版本

**云端调试**
- 登录 [UniCloud 控制台](https://unicloud.dcloud.net.cn/)
- 查看云函数日志
- 管理数据库数据

### 常见开发任务

**添加新页面**
1. 在 `pages/` 目录创建页面文件
2. 在 `pages.json` 中注册页面路由
3. 如需 TabBar，添加到 `tabBar.list`

**修改用户登录配置**
1. 前端: `uni_modules/uni-id-pages/config.js`
2. 云端: `uni_modules/uni-config-center/uniCloud/cloudfunctions/common/uni-config-center/uni-id/config.json`

**自定义样式**
- 全局变量: `uni.scss`
- 页面样式: 各页面的 `<style>` 块
- 组件样式: `components/` 目录下的 `.vue` 文件

## 用户认证系统 (uni-id-pages)

### 支持的登录方式
- 手机号验证码登录
- 用户名密码登录
- 微信登录 (小程序)
- 微信手机号登录
- Apple 登录
- 支付宝登录
- QQ 登录
- 邮箱验证码登录
- 一键登录 (App端)

### 核心云函数 (uni-id-co)
位于 `uni_modules/uni-id-pages/uniCloud/cloudfunctions/uni-id-co/`

**模块结构**
- `module/login/` - 登录相关
- `module/register/` - 注册相关
- `module/account/` - 账户管理
- `module/relate/` - 绑定/解绑第三方账号
- `module/verify/` - 验证码相关
- `module/utils/` - 工具函数

### 用户认证流程
1. **初始化**: `App.vue` 调用 `uniIdPageInit()`
2. **登录**: 用户选择登录方式 → 调用对应云函数 → 获取 token
3. **状态管理**: uni-id-pages 自动管理登录状态
4. **路由守卫**: `pages.json` 中的 `uniIdRouter` 配置自动拦截未登录访问

## 数据库结构

### 核心数据表
- `uni-id-users` - 用户信息
- `uni-id-sessions` - 会话信息
- `uni-id-device` - 设备信息

## 静态资源管理

### 图标资源
- TabBar 图标: `static/tabbar/`
- 首页图标: `static/home/`
- 通用图标: `static/images/`

### 图片命名规范
- 使用英文小写和下划线
- 例如: `icon_box.png`, `banner_mall.png`

## 样式规范

### SCSS 变量
```scss
// 颜色
$uni-color-primary: #007aff;    // 主色调
$uni-color-error: #dd524d;      // 错误色

// 字体大小
$uni-font-size-base: 14px;
$uni-font-size-lg: 16px;

// 间距
$uni-spacing-row-base: 10px;
```

### 项目特色样式
- **品牌橙色**: `#F7821B` (首页头部、按钮)
- **卡片圆角**: `20rpx`
- **悬浮按钮**: 右下角定位，z-index: 99

## 依赖管理

### 关键依赖
- `uni-id-pages`: 用户中心
- `uni-captcha`: 验证码
- `uni-config-center`: 配置管理
- `uni-open-bridge-common`: 开放平台桥接
- `uni-cloud-s2s`: 云服务通信

### 安装依赖
```bash
# uni-app 项目通常不需要手动安装依赖
# 通过 HBuilderX 的插件市场安装
# 或使用 uni_modules 机制
```

## 部署与发布

### 微信小程序发布流程
1. 在 HBuilderX 中点击 "发行"
2. 选择 "小程序-微信"
3. 上传代码到微信平台
4. 在微信后台提交审核

### UniCloud 部署
1. 在 HBuilderX 中右键 `uniCloud-aliyun` 目录
2. 选择 "上传所有云函数/云对象"
3. 配置云函数环境变量

## 注意事项

### 开发规范
1. **保持简洁**: 遵循 KISS 原则，避免过度工程化
2. **渐进开发**: 通过多轮对话迭代，明确需求后再编码
3. **代码审查**: 完成阶段性任务后进行代码审查

### 常见问题
- **登录失败**: 检查 `uni-id-pages/config.js` 与云端配置是否一致
- **云函数调用失败**: 检查 UniCloud 绑定和云函数上传状态
- **样式不生效**: 检查 SCSS 编译状态和样式作用域

### 安全提醒
- 不要在代码中硬编码敏感信息（API Key、密钥等）
- 用户密码必须使用云端加密存储
- 生产环境开启请求签名验证

## 文档与资源

- [uni-app 官方文档](https://uniapp.dcloud.net.cn/)
- [uni-id-pages 文档](https://uniapp.dcloud.net.cn/uniCloud/uni-id-pages.html)
- [UniCloud 文档](https://uniapp.dcloud.net.cn/uniCloud/)

## 联系方式

项目作者: xiaoluobu7
微信: xiaoluobu7
